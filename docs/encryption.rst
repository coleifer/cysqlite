.. _encryption:

Encryption
==========

Two distributions embed an encryption library in place of SQLite, see
:ref:`encrypted-wheels`:

* ``cysqlite-sqlcipher`` embeds `SQLCipher <https://www.zetetic.net/sqlcipher/>`_.
* ``cysqlite-sqlite3mc`` embeds
  `SQLite3 Multiple Ciphers <https://utelle.github.io/SQLite3MultipleCiphers/>`_
  (sqlite3mc).

Both work like regular cysqlite, except that you set a key on the connection
before anything reads or writes the database. You can check which library you
have with :data:`build`:

.. code-block:: python

    >>> cysqlite.build
    'sqlcipher'

Setting the key
---------------

Pass the key as the first entry in ``pragmas``, so that it is applied each
time the connection is opened:

.. code-block:: python

    db = cysqlite.connect('app.db', pragmas={'key': 'my passphrase'})

cysqlite automatically quotes the value of ``key``, ``rekey`` and their ``hex``
and ``text`` forms, whether specified here or in :meth:`Connection.pragma`.

``PRAGMA key`` succeeds whether or not the key was correct. An incorrect key is
reported by the first statement that reads the database:

.. code-block:: python

    db = cysqlite.connect('app.db', pragmas={'key': 'wrong'})
    db.execute('select * from notes')
    # DatabaseCorruptError: file is not a database

If one of your other pragmas reads the file, as ``journal_mode`` does, then
:func:`connect` raises the error instead.

To test the key yourself, call :meth:`Connection.check_database`. It queries
``sqlite_master`` and returns ``False`` if the database cannot be read:

.. code-block:: python

    db = cysqlite.connect('app.db', pragmas={'key': passphrase})
    if not db.check_database():
        raise ValueError('wrong passphrase')

Opening an encrypted database is slow by design, because the key is derived
from the passphrase each time. It takes around 100 ms with SQLCipher and 25 ms
with sqlite3mc at their default settings, so it's recommended to reuse
connections. :class:`cysqlite.utils.Pool` and :mod:`cysqlite.aio` accept the
same ``pragmas``:

.. code-block:: python

    pool = Pool('app.db', pragmas={'key': 'my passphrase'})

Changing the key
----------------

Use ``rekey`` on a connection that was opened with the current key:

.. code-block:: python

    db.pragma('rekey', 'new passphrase')

Any other open connection still has the old key and will fail on its next
read, so close them before changing it.

Encrypting an existing database
-------------------------------

With SQLCipher you attach a new database that has a key, and copy everything
into it with ``sqlcipher_export``:

.. code-block:: python

    db = cysqlite.connect('plain.db')
    db.execute('attach database ? as enc key ?', ('encrypted.db', passphrase))
    db.execute("select sqlcipher_export('enc')")
    db.detach('enc')

Decrypting is the same operation in the other direction. Open the encrypted
database and export it into one attached with an empty key (``key ''``).

sqlite3mc converts the file in place, and an empty key removes the encryption:

.. code-block:: python

    db = cysqlite.connect('plain.db')
    db.pragma('rekey', 'my passphrase')  # Encrypt.
    db.pragma('rekey', '')               # Decrypt.

Cipher settings
---------------

Cipher settings are pragmas as well, and where they go depends on the library.
With sqlite3mc they come before the key:

.. code-block:: python

    db = cysqlite.connect('app.db', pragmas={
        'cipher': 'aes256cbc',
        'key': 'my passphrase'})

With SQLCipher they come after it:

.. code-block:: python

    db = cysqlite.connect('app.db', pragmas={
        'key': 'my passphrase',
        'cipher_page_size': 8192})

A setting in the wrong position is ignored without an error. You also have to
pass the same settings every time you open the database.

sqlite3mc can open databases created by SQLCipher 4 using its ``sqlcipher``
cipher:

.. code-block:: python

    db = cysqlite.connect('sqlcipher.db', pragmas={
        'cipher': 'sqlcipher{legacy=4}',
        'key': 'my passphrase'})

Attached databases
------------------

A database attached with :meth:`Connection.attach` is opened with the key of
the main database. To attach one that has a different key, or that is not
encrypted, give the key in SQL:

.. code-block:: python

    db.execute('attach database ? as other key ?', ('other.db', passphrase))

    # An empty key attaches a plaintext database.
    db.execute("attach database 'plain.db' as plain key ''")

Backups and copies
------------------

To back up an encrypted database, open the destination with a key and use
:meth:`Connection.backup`. The backup is encrypted with the destination's key,
which can be different from the source's:

.. code-block:: python

    dest = cysqlite.connect('backup.db', pragmas={'key': 'my passphrase'})
    db.backup(dest)

:meth:`Connection.backup_to_file` does not work here, because it opens the
destination without a key. It raises ``OperationalError``, as does a backup
into a ``:memory:`` database.

``VACUUM INTO`` writes a copy that is encrypted with the same key as the
source. :meth:`Connection.serialize` returns the decrypted database.

Pitfalls
--------

The standard ``cysqlite`` build ignores ``PRAGMA key``. Since all three
distributions install as ``cysqlite``, you can check your build at startup:

.. code-block:: python

    if cysqlite.build == 'sqlite3':
        raise RuntimeError('cysqlite was built without encryption')

sqlite3mc treats an empty key as no key and writes the database unencrypted,
where SQLCipher raises an error.

The passphrase is stored in :attr:`Connection.pragmas`, and any
:meth:`Connection.trace` callback will see it in the ``PRAGMA key`` statement.
