.. _api:


API
===

cysqlite APIs roughly follow the standard lib ``sqlite3`` module.

Module
------

.. function:: connect(database, flags=None, timeout=5.0, vfs=None, \
       uri=False, cached_statements=100, extensions=True, \
       row_factory=None, autoconnect=True, pragmas=None, \
       journal_mode=None)

   Open a :class:`Connection` to the provided database.

   :param database: database filename or ``':memory:'`` for an in-memory database.
   :type database: str, ``pathlib.Path``
   :param int flags: control how database is opened. See :ref:`sqlite-connection-flags`.
   :param float timeout: seconds to retry acquiring write lock before raising
       a :class:`OperationalError` when table is locked.
   :param str vfs: VFS to use, optional.
   :param bool uri: Allow connecting using a URI.
   :param int cached_statements: Size of statement cache.
   :param bool extensions: Support run-time loadable extensions via the C API,
       exposed at :meth:`Connection.load_extension`. SQLite's load_extension()
       builtin function is still disabled - use :meth:`~Connection.enable_load_extension`
       to enable.
   :param row_factory: Factory implementation for constructing rows, e.g. :class:`Row`
   :param bool autoconnect: Open connection when instantiated.
   :param dict pragmas: Optional mapping of pragmas to specify when connection
      is opened, e.g. ``{'journal_mode': 'wal'}``. The dict is copied
      internally and is not mutated by the connection.
   :param str journal_mode: Convenience shorthand for setting the
      ``journal_mode`` pragma at connect time, e.g. ``'wal'``. Equivalent to
      including ``'journal_mode'`` in *pragmas*. An explicit entry in
      *pragmas* takes precedence.
   :return: Connection to database.
   :rtype: :class:`Connection`

   Default flags are ``SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE``. If ``uri``
   is set **or** the database name begins with ``'file:'``, ``SQLITE_OPEN_URI``
   will be included.

   Example:

   .. code-block:: python

      # Create a connection with a 1s timeout and use the cysqlite Row for
      # query result tuples.
      conn = connect('app.db', timeout=1.0, row_factory=Row)

.. function:: status(flag)

   Read the current and highwater values for the given status flag.

   :param int flag: status values to read.
   :return: (current, highwater)
   :rtype: tuple

   Example:

   .. code-block:: python

      from cysqlite import status, SQLITE_STATUS_MEMORY_USED

      # How much memory has SQLite allocated across all connections?
      current, highwater = status(SQLITE_STATUS_MEMORY_USED)
      print(f'SQLite is using {current} bytes (peak: {highwater})')

   .. seealso:: :ref:`sqlite-status-flags`

.. data:: build

   Library cysqlite was built with: ``'sqlite3'``, ``'sqlcipher'`` or
   ``'sqlite3mc'``.

.. data:: sqlite_version

   Version number of the runtime SQLite library as a string.

.. data:: sqlite_version_info

   Version number of the runtime SQLite library as a tuple of integers.

.. data:: threadsafety

   Integer constant required by the DB-API 2.0, stating the level of thread
   safety the cysqlite module supports. This attribute is set based on the
   default threading mode the underlying SQLite library is compiled with.
   The SQLite threading modes are:

   * Single-thread. All mutexes are disabled and SQLite is unsafe to use in
     more than a single thread at once.
   * Multi-thread. SQLite can be safely used by multiple threads provided that
     no single database connection is used simultaneously in two or more
     threads.
   * Serialized. SQLite can be safely used by multiple threads with no
     restriction.

   The value of this constant is determined by ``sqlite3_threadsafe()``, and
   will return one of three values:

   * 0 = SQLite is not thread-safe.
   * 1 = The module may be used in a multi-threaded application, but
     Connections cannot be shared by threads.
   * 3 = Connections may be shared by threads, no restrictions.

.. function:: compile_option(opt)

   :param str opt: option name, e.g. ``'ENABLE_FTS5'``.
   :rtype: int

   Return ``1`` if the given option was defined when the SQLite library was
   compiled, else ``0``. The ``SQLITE_`` prefix may be omitted and matching is
   case-insensitive.

.. function:: complete_statement(sql)

   :param str sql: SQL string.
   :rtype: bool

   Return whether the string appears to contain one or more complete SQL
   statements. Behaves like the stdlib helper of the same name.

.. function:: vfs_list()

   :rtype: list

   Return the names of the registered `VFS <https://www.sqlite.org/vfs.html>`_
   implementations, the default VFS first.

.. data:: apilevel

   The string ``'2.0'``, required by the DB-API 2.0.

.. data:: paramstyle

   The string ``'qmark'``, required by the DB-API 2.0.

.. data:: Binary

   Alias for :class:`memoryview`, required by the DB-API 2.0 for wrapping
   binary values.

.. data:: version
.. data:: version_info

   Version of cysqlite itself, as a string and as a tuple of integers.


Connection
----------

.. class:: Connection(database, flags=None, timeout=5.0, vfs=None, \
        uri=False, cached_statements=100, extensions=True, \
        row_factory=None, autoconnect=True, pragmas=None, \
        journal_mode=None)

   Open a :class:`Connection` to the provided database.

   :param database: database filename or ``':memory:'`` for an in-memory database.
   :type database: str, ``pathlib.Path``
   :param int flags: control how database is opened. See :ref:`sqlite-connection-flags`.
   :param float timeout: seconds to retry acquiring write lock before giving up.
   :param str vfs: VFS to use, optional.
   :param bool uri: Allow connecting using a URI.
   :param int cached_statements: Size of statement cache.
   :param bool extensions: Support run-time loadable extensions via the C API,
       exposed at :meth:`Connection.load_extension`. SQLite's load_extension()
       builtin function is still disabled - use :meth:`~Connection.enable_load_extension`
       to enable.
   :param row_factory: Factory implementation for constructing rows, e.g. :class:`Row`
   :param bool autoconnect: Open connection when instantiated.
   :param dict pragmas: Optional mapping of pragmas to specify when connection
      is opened, e.g. ``{'journal_mode': 'wal'}``. The dict is copied
      internally and is not mutated by the connection.
   :param str journal_mode: Convenience shorthand for setting the
      ``journal_mode`` pragma at connect time, e.g. ``'wal'``. Equivalent to
      including ``'journal_mode'`` in *pragmas*. An explicit entry in
      *pragmas* takes precedence.

   Default flags are ``SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE``. If ``uri``
   is set **or** the database name begins with ``'file:'``, ``SQLITE_OPEN_URI``
   will be included.

   Examples:

   .. code-block:: python

      # Simple connection
      conn = cysqlite.Connection('app.db')

      # In-memory database
      conn = cysqlite.Connection(':memory:')

      # Read-only connection
      conn = cysqlite.Connection('data.db',
                                 flags=cysqlite.SQLITE_OPEN_READONLY)

      # Custom row factory
      conn = cysqlite.Connection('app.db', row_factory=cysqlite.Row)

   The connection is a context manager and decorator. Entering opens the
   connection if it is closed. When the outermost block exits, any open
   transaction is rolled back and the connection is closed. Nested blocks do
   nothing on exit. Use :meth:`~Connection.atomic` for transactions.

   .. code-block:: python

      with cysqlite.connect('app.db') as conn:
          conn.execute('insert into users (name) values (?)', ('alice',))

      # Connection is closed.

      @conn
      def count_users():
          return conn.execute_scalar('select count(*) from users')

   .. attribute:: row_factory

      Factory for creating row instances from query results, e.g. :class:`Row`.
      By default rows are returned as ``tuple`` instances.

   .. attribute:: print_callback_tracebacks

      Print tracebacks for exceptions raised in user-defined callbacks. Since
      these callbacks are executed by SQLite, exceptions may not propagate in
      cases where the SQLite callback specifies no return code (e.g. rollback
      hooks).

   .. property:: callback_error

      Return the most-recent error raised inside a user-defined callback. Upon
      reading (or when the database is closed, or when a raised error chains
      it as ``__cause__``) this value is cleared.

   .. attribute:: database
                  flags
                  timeout
                  vfs
                  uri
                  cached_statements
                  extensions
                  pragmas

      The constructor arguments, read again each time the connection opens.
      :meth:`~Connection.pragma` with ``permanent=True`` adds to ``pragmas``.

   .. method:: register_adapter(python_type, fn)

      Register an adapter for Python data-types used as bound parameters, e.g.
      automatically serialize ``dict`` as JSON.

      The ``fn`` function accepts a single value and converts it to the
      appropriate type supported natively by SQLite (see :ref:`sqlite-notes`).

      :param python_type: python data-type to adapt, e.g. ``dict``.
      :param fn: ``callable`` that accepts a single value and adapts it.

      Data-type matching is exact, inheritance is not checked.

      Example:

      .. code-block:: python

         db = cysqlite.connect(':memory:')

         # Automatically serialize dict as JSON.
         db.register_adapter(dict, json.dumps)

         # Or use the `adapter()` decorator.
         @db.adapter(datetime.datetime)
         def adapt_datetime(value):
             # Converts datetimes to a UNIX timestamp.
             return value.timestamp()

         # Store Decimal as TEXT to avoid floating-point precision errors.
         @db.adapter(Decimal)
         def adapt_decimal(value):
             return str(value)

         vals = [
             {'key': 'value'},
             datetime.datetime(2026, 1, 2, 3, 4, 5),
             Decimal('1.3'),
         ]
         for val in vals:
             res = db.execute_scalar('select ?', (val,))
             print(f'{res} ({type(res)})')

         # {"key": "value"} (<class 'str'>)
         # 1767344645.0 (<class 'float'>)
         # 1.3 (<class 'str'>)

      .. seealso:: :meth:`Connection.register_converter`

   .. method:: adapter(python_type)

      Decorator for registering user-defined adapter.

      :param python_type: python data-type to adapt, e.g. ``dict``.

      .. code-block:: python

         db = cysqlite.connect(':memory:')

         @db.adapter(dict)
         def adapt_dict(value):
             return json.dumps(value)

      .. seealso:: :meth:`Connection.register_adapter`

   .. method:: unregister_adapter(python_type)

      Unregister adapter for the given Python type.

      :param python_type: python type to unregister.
      :return: True or False if adapter was found and removed.

   .. method:: register_converter(data_type, fn)

      Register a converter for non-standard data-types declared in SQLite, e.g.
      ``DATETIME`` or ``NUMERIC(x, y)``. SQLite can only natively store a
      handful of data-types (see :ref:`sqlite-notes` for details).

      The ``fn`` function accepts a single value and converts it. ``fn(value)``
      will **not** be called if the value is ``None``, so you do not need to
      test for ``value is None`` in your converter functions.

      :param str data_type: declared SQLite data-type to apply conversion to.
      :param fn: ``callable`` that accepts a single value and converts it.

      The converter ``data_type`` uses the following rules for matching what
      SQLite tells us:

      * Matching is case-insensitive, e.g. ``JSON`` or ``json`` is fine.
      * Split on the first space or ``"("`` character, e.g. if SQLite
        tells us the data-type is ``NUMERIC(10, 2)``, cysqlite will attempt to
        find a converter named ``numeric``.

      .. seealso:: :meth:`Connection.converter` decorator.

      Example:

      .. code-block:: python

         db = cysqlite.connect(':memory:')

         # Automatically parse and load data declared as JSON.
         db.register_converter('json', json.loads)

         # Or use the `converter()` decorator.
         @db.converter('datetime')
         def convert_datetime(value):
             # Converts our ISO-formatted date string into a python datetime.
             return datetime.datetime.fromisoformat(value)

         # Handle decimal data, matches NUMERIC or NUMERIC(10, 2).
         @db.converter('numeric')
         def convert_numeric(value):
             return Decimal(value).quantize(Decimal('1.00'))

         db.execute('create table vals (ts datetime, js json, dec numeric(10, 2))')

         # Create a TZ-aware datetime, a JSON object and a Decimal.
         ts = datetime.datetime(2026, 1, 2, 3, 4, 5).astimezone(datetime.timezone.utc)
         js = {'key': {'nested': 'value'}, 'arr': ['i0', 1, 2., None]}
         dec = Decimal('1.3')

         # When we INSERT the JSON, we need to dump it to string.
         db.execute('insert into vals (ts, js, dec) values (?, ?, ?)',
                    (ts, json.dumps(js), dec))

         # When reading back the data, it is converted automatically based on
         # the declared column types.
         row = db.execute_one('select * from vals')
         assert row == (ts, js, dec)

      NULL values from SQLite are not converted, so your converter function
      does not need to handle ``None``:

      .. code-block:: python

         db.execute('insert into vals (ts, js, dec) values (?, ?, ?)',
                    (None, None, None))

         # Converters are not applied when value is NULL/None.
         row = db.execute_one('select * from vals')
         assert row == (None, None, None)

      .. seealso::  :ref:`sqlite-notes` for more information on SQLite data-types.

   .. method:: converter(data_type)

      Decorator for registering user-defined converters.

      :param str data_type: declared SQLite data-type to apply conversion to.

      .. code-block:: python

         db = cysqlite.connect(':memory:')

         @db.converter('datetime')
         def convert_datetime(value):
             # Converts our ISO-formatted date string into a python datetime.
             return datetime.datetime.fromisoformat(value)

      .. seealso:: :meth:`Connection.register_converter`

   .. method:: unregister_converter(data_type)

      Unregister converter for the given data type.

      :param str data_type: declared SQLite data-type to apply conversion to.
      :return: True or False if data-type was found and removed.

   .. method:: register_type(data_type=None, converter=None, python_type=None, adapter=None)

      :param str data_type: declared SQLite data-type to apply conversion to.
      :param converter: ``callable`` that accepts a single value and converts it.
      :param python_type: python data-type to adapt, e.g. ``dict``.
      :param adapter: ``callable`` that accepts a single value and adapts it.

      Short-hand method to register a converter and an adapter at once.

      Example:

      .. code-block:: python

         db.register_type('json', json.loads, dict, json.dumps)

   .. method:: connect()

      Open connection to the database.

      :return: ``True`` if database was previously closed and is now open. If
          database was already open returns ``False``.
      :rtype: bool
      :raises: :class:`OperationalError` if opening database fails.

      All previously-registered user-defined functions, aggregates, window
      functions, collations and table functions will be restored, along with
      any permanent pragmas. Hooks (commit, rollback, update, authorizer,
      trace and progress) are not restored and must be re-registered.

   .. method:: close(force=False)

      Close the database, finalizing all cursors and other hooks and handles
      associated with the active connection.

      :param bool force: Force close, even if transaction is open (any open
          transaction will be rolled-back).
      :return: ``True`` if database was previously open and is now closed. If
          database was already closed returns ``False``.
      :rtype: bool
      :raises: :class:`OperationalError` if transaction is still active (and
          ``force`` not specified), **or** :class:`InternalError` if an error
          occurs while closing the connection.

   .. method:: is_closed()

      :return: whether database is currently closed.
      :rtype: bool

   .. method:: cursor()

      Create a reusable cursor for executing queries.

      :return: a cursor for executing queries.
      :rtype: :class:`Cursor`

      .. seealso:: :class:`Cursor`

      .. note::
          The use of :meth:`~Connection.cursor` is optional. There is no
          performance difference between creating a cursor and calling
          :meth:`Cursor.execute` versus calling :meth:`Connection.execute`.

   .. method:: execute(sql, params=None, row_factory=SENTINEL)

      Create a new :class:`Cursor` and call :meth:`~Cursor.execute` with the
      given *sql* and *params*.

      :param str sql: SQL query to execute.
      :param params: parameters for query (optional).
      :type params: tuple, list, sequence, dict, or ``None``.
      :param row_factory: overrides :attr:`~Connection.row_factory` for this
         cursor. ``None`` returns plain tuples.
      :return: cursor object.
      :rtype: :class:`Cursor`

      Example:

      .. code-block:: python

         db.execute('create table kv ("id" integer primary key, "key", "value")')

         # Iterate over results from a bulk-insert.
         curs = db.execute('insert into kv (key, value) values (?, ?), (?, ?) '
                           'returning id, key', ('k1', 'v1', 'k2', 'v2'))
         for (i, k) in curs:
             print(f'inserted {k} with id={i}')

         # Retrieve a single row result. Use a named parameter.
         curs = db.execute('select * from kv where id = :pk', {'pk': 1})
         row = curs.fetchone()
         print(f'retrieved row 1: {row}')

         # Empty result set.
         curs = db.execute('select * from kv where id = 0')
         assert curs.fetchone() is None
         assert curs.fetchall() == []

         # Use a Row for this query only.
         row = db.execute('select * from kv', row_factory=Row).fetchone()
         print(row.key)

   .. method:: executemany(sql, seq_of_params)

      Create a new :class:`Cursor` and call :meth:`~Cursor.executemany` with
      the given *sql* and *seq_of_params*.

      Queries executed by :meth:`~Connection.executemany` must not return any
      result rows, or this will result in an :class:`OperationalError`.

      :param str sql: SQL query to execute.
      :param seq_of_params: iterable of parameters to repeatedly execute the
        query with.
      :type seq_of_params: sequence of: tuple, list, sequence, or dict.
      :return: cursor object.
      :rtype: :class:`Cursor`

      Example:

      .. code-block:: python

         db.execute('create table kv ("id" integer primary key, "key", "value")')

         curs = db.executemany('insert into kv (key, value) values (?, ?)',
                               [('k1', 'v1'), ('k2', 'v2'), ('k3', 'v3')])
         print(curs.lastrowid)  # 3.
         print(curs.rowcount)  # 3.

         curs = db.executemany('insert into kv (key, value) values (:k, :v)',
                               [{'k': 'k4', 'v': 'v4'}, {'k': 'k5', 'v': 'v5'}])
         print(curs.lastrowid)  # 5.
         print(curs.rowcount)  # 2.

   .. method:: executescript(sql)

      Execute the SQL statement(s) in *sql*.

      :param str sql: One or more SQL statements to execute in a script.
      :return: cursor object.
      :rtype: :class:`Cursor`

      Unlike :mod:`sqlite3`, this method does **not** issue an implicit
      ``COMMIT`` before executing. If called inside an :meth:`atomic` or
      :meth:`transaction` block the script runs within that transaction.
      If called in autocommit mode each statement commits individually.
      To run a script as a single atomic unit, wrap it explicitly:

      .. code-block:: python

          with db.atomic():
              db.executescript(sql)

      Example:

      .. code-block:: python

         db.executescript("""
             begin;
             create table users (
                id integer not null primary key,
                name text not null,
                email text not null);
             create index users_email ON users (email);

             create table tweets (
                id integer not null primary key,
                content text not null,
                user_id integer not null references users (id),
                timestamp integer not null);

             commit;
         """)

   .. method:: execute_one(sql, params=None)

      Create a new :class:`Cursor` and call :meth:`~Cursor.execute` with the
      given *sql* and *params*. Returns the first result row, if one exists.

      :param str sql: SQL query to execute.
      :param params: parameters for query (optional).
      :type params: tuple, list, sequence, dict, or ``None``.
      :return: first row or ``None`` if no results.
      :rtype: tuple, :class:`Row`, or ``None``

      Example:

      .. code-block:: python

         row = db.execute_one('select * from users where id = ?', (1,))

         row = db.execute_one('select * from users where name = :username',
                              {'username': 'charlie'})

   .. method:: execute_scalar(sql, params=None)

      Create a new :class:`Cursor` and call :meth:`~Cursor.execute` with the
      given *sql* and *params*. Returns the first value of the first result
      row, if one exists.

      :param str sql: SQL query to execute.
      :param params: parameters for query (optional).
      :type params: tuple, list, sequence, dict, or ``None``.
      :return: a single value or ``None`` if no result.

      .. code-block:: python

         count = db.execute_scalar('select count(*) from users')

   .. method:: begin(lock=None)

      Begin a transaction.

      If a transaction is already active, raises :class:`OperationalError`.

      :param str lock: type of SQLite lock to acquire, ``DEFERRED`` (default),
         ``IMMEDIATE``, or ``EXCLUSIVE``.

      .. note::
          SQLite does not support nesting transactions using BEGIN/COMMIT. To
          have nested transactions, use SAVEPOINTs. SAVEPOINTs are safe to
          nest.

          To avoid having to do book-keeping, use :meth:`Connection.atomic` to
          decorate or wrap blocks which need to be executed atomically within a
          transactional context. The appropriate wrapper (transaction or
          savepoint) will automatically be used.

          See :meth:`Connection.atomic` for details.

      .. code-block:: python

         db = connect(':memory:')

         assert db.autocommit()  # Autocommit mode by default.

         db.begin()  # Now we are in a transaction.
         assert not db.autocommit()
         db.commit()

         assert db.autocommit()  # Back in autocommit mode.

   .. method:: commit()

      Commit the current transaction.

      If no transaction is active, raises :class:`OperationalError`.

      .. seealso:: :meth:`Connection.atomic`

   .. method:: rollback()

      Roll-back the currently-active transaction.

      If no transaction is active, raises :class:`OperationalError`.

      .. seealso:: :meth:`Connection.atomic`

   .. method:: autocommit()

      Returns whether the database is in **autocommit** mode (no transaction is
      currently active).

      :rtype: bool

      .. code-block:: python

         db = connect(':memory:')

         # We are in autocommit-mode by default.
         assert db.autocommit()

         db.begin()
         assert not db.autocommit()  # We are in a transaction.
         db.commit()

         with db.atomic():
             assert not db.autocommit()  # In a transaction.

         assert db.autocommit()  # Back in autocommit mode.

   .. property:: in_transaction

      Returns whether a transaction is currently active.

      :rtype: bool

   .. method:: atomic(lock=None)

      Create a context-manager which runs any queries in the wrapped block in
      a transaction (or savepoint when blocks are nested).

      Calls to :meth:`~Connection.atomic` can be nested.

      :meth:`~Connection.atomic` can also be used as a decorator.

      :param str lock: type of SQLite lock to acquire, ``DEFERRED`` (default),
         ``IMMEDIATE``, or ``EXCLUSIVE`` (only effective for outermost
         transaction).

      Example code:

      .. code-block:: python

         # All queries within the wrapped blocks are run inside a transaction
         # (or savepoint, when nested). When the block exits, the block will be
         # committed. If an unhandled exception occurs, the block will be
         # rolled back.
         with db.atomic() as txn:
             db.execute('...')

             with db.atomic() as nested_txn:
                 db.execute('...')

             # nested_txn is committed now.

         # Both blocks committed.

         @db.atomic()
         def atomic_function():
             # All queries run inside a transaction (or savepoint) and commit
             # when the function returns, or roll-back if an exception occurs.
             db.execute('...')

      Transactions and save-points can be explicitly committed or rolled-back
      within the wrapped block. If this occurs, a new transaction or savepoint
      is begun immediately after the commit/rollback.

      Example:

      .. code-block:: python

         with db.atomic() as txn:
             db.execute('insert into users (username) values (?)', ('alice',))
             txn.commit()  # Changes are saved and a new transaction begins.

             db.execute('insert into users (username) values (?)', ('bob',))
             txn.rollback()  # "bob" will not be saved.

             with db.atomic() as nested:
                 db.execute('insert into users (username) values (?)', ('carl',))
                 nested.rollback()  # Rollback occurs, new savepoint begins.

                 db.execute('insert into users (username) values (?)', ('dale',))

         # Block has exited - transactions implicitly committed.

         # Print the usernames of all users.
         print(db.execute('select username from users').fetchall())

         # Prints [('alice',), ('dale',)]

   .. method:: transaction(lock=None)

      Create a context-manager that runs all queries in the wrapped block in
      a transaction.

      Calls to :meth:`~Connection.transaction` can be nested but **only the outer-most**
      transaction is used for implicit commits.

      :meth:`~Connection.transaction` can also be used as a decorator.

      :param str lock: type of SQLite lock to acquire, ``DEFERRED`` (default),
         ``IMMEDIATE``, or ``EXCLUSIVE``.

      Example:

      .. code-block:: python

         # Use as a context-manager. Commits on success, rolls back on error.
         with db.transaction() as txn:
             db.execute('insert into users (name) values (?)', ('alice',))
             db.execute('insert into users (name) values (?)', ('bob',))

         # Use as a decorator.
         @db.transaction()
         def create_user(name, email):
             db.execute('insert into users (name, email) values (?, ?)',
                        (name, email))

         # Acquire an EXCLUSIVE lock immediately to prevent other writers.
         with db.transaction('EXCLUSIVE') as txn:
             db.execute('update counters set n = n + 1 where name = ?', ('hits',))

      .. note::
         Most applications should prefer :meth:`Connection.atomic`, which
         automatically uses a transaction at the outermost level and
         savepoints for nested calls.

   .. method:: savepoint(sid=None)

      Create a context-manager that runs all queries in the wrapped block in
      a savepoint.

      Calls to :meth:`~Connection.savepoint` can be nested.

      :meth:`~Connection.savepoint` can also be used as a decorator.

      :param str sid: savepoint id (optional).

      Example:

      .. code-block:: python

         with db.transaction():
             db.execute('insert into users (name) values (?)', ('alice',))

             # Nested savepoint - can be rolled back independently.
             with db.savepoint() as sp:
                 db.execute('insert into users (name) values (?)', ('bob',))
                 sp.rollback()  # Only 'bob' is rolled back.

             # 'alice' is still present when the transaction commits.

      .. note::

         Most applications should prefer :meth:`Connection.atomic`, which
         automatically uses a transaction at the outermost level and
         savepoints for nested calls.

   .. method:: changes()

      Return the number of rows modified, inserted or deleted by the most
      recently completed INSERT, UPDATE or DELETE statement on the database
      connection.

      See `sqlite3_changes <https://www.sqlite.org/c3ref/changes.html>`_
      for details on what operations are counted.

      :rtype: int

   .. method:: total_changes()

      Return the total number of rows inserted, modified or deleted by **all**
      INSERT, UPDATE or DELETE statements completed since the database
      connection was opened, including those executed as part of triggers.

      See `sqlite3_total_changes <https://www.sqlite.org/c3ref/total_changes.html>`_
      for details on what operations are counted.

      :rtype: int

   .. method:: last_insert_rowid()

      Return the rowid of the most recent successful INSERT into a rowid table
      or virtual table on database connection. Inserts into WITHOUT ROWID
      tables are not recorded. If no successful INSERTs into rowid tables have
      ever occurred on the database connection, returns zero.

      See `sqlite3_last_insert_rowid <https://www.sqlite.org/c3ref/last_insert_rowid.html>`_
      for more details.

      :rtype: int

   .. method:: interrupt()

      Cause any pending database operation to abort and return at its earliest
      opportunity. Call it from another thread.

      Example:

      .. code-block:: python

         # Give up after 5 seconds.
         timer = threading.Timer(5, db.interrupt)
         timer.start()
         try:
             db.execute('select * from big_a, big_b, big_c').fetchall()
         except OperationalError:
             print('Query was interrupted.')
         finally:
             timer.cancel()

      To make long queries respond to Ctrl-C, register a
      :meth:`~Connection.progress` callback, e.g.
      ``db.progress(lambda: 0, 10000)``.

   .. method:: status(flag)

      Read the current and highwater values for the given db status flag.

      :param int flag: status values to read.
      :return: (current, highwater)
      :rtype: tuple

      .. seealso:: :ref:`sqlite-status-flags`

      Example:

      .. code-block:: python

         db = connect('app.db')

         # Execute a query.
         db.execute('select * from register').fetchall()

         # Get the amount of memory used by cached data (pages, schema, etc).
         current, highwater = db.status(SQLITE_DBSTATUS_CACHE_USED)
         print(f'Cache: {current} bytes (peak: {highwater})')

   .. method:: pragma(key, value=SENTINEL, database=None, multi=False, permanent=False)

      Read or write a SQLite `pragma <https://www.sqlite.org/pragma.html#toc>`_
      to check or adjust run-time behavior.

      :param str key: pragma name.
      :param value: value to use (when setting pragma). Value is inserted into
         the SQL as-is, except for encryption keys (``key``, ``rekey``, e.g.),
         which are quoted by the driver.
      :param str database: database name to apply pragma to, optional.
      :param bool multi: when ``True``, return all results. Useful for pragmas
         that return multiple rows of data, e.g. ``table_list``.
      :param bool permanent: Restore this pragma if connection closes and is
         re-opened with ``connect()``. Requires a ``value`` and cannot be
         combined with ``database``, since attached databases are not restored
         on reconnect.
      :return: the value of the specified pragma, or a :class:`Cursor` if ``multi``
         was specified.

      Example:

      .. code-block:: python

         db = connect('app.db')

         # Set database to WAL-mode, which allows multiple readers to co-exist
         # with a single writer.
         db.pragma('journal_mode', 'wal')

         # Log the cache size.
         cache_size = db.pragma('cache_size')
         if cache_size < 0:
             # Negative values are KiB.
             size_in_kb = abs(cache_size)
         else:
             # Positive values are in pages.
             size_in_kb = cache_size * db.pragma('page_size') // 1024

         print(f'Cache size: {size_in_kb}')

         # List all tables in the database.
         for row in db.pragma('table_list', multi=True):
             print(row[1])  # Print just the table name.

   .. method:: check_database()

      Test whether the database can be read, by querying ``sqlite_master``.

      :return: ``False`` if the file is not a database, is corrupt, or was
         opened with the wrong encryption key (see :ref:`encryption`).
         ``True`` otherwise, including for a new database.
      :rtype: bool

      Other errors, such as a locked database, are raised.

   .. method:: get_tables(database=None)

      List all tables in the database.

      :param str database: database name, optional.
      :return: ``list`` of table names.

   .. method:: get_views(database=None)

      List all VIEWs in the database.

      :param str database: database name, optional.
      :return: ``list`` of :class:`View` tuples.

      Example:

      .. code-block:: python

         print(db.get_views())
         # [View(name='entries_public',
         #       sql='CREATE VIEW entries_public AS SELECT ... '),
         #  View(...),
         #  ...]

   .. method:: get_indexes(table, database=None)

      List all INDEXES on the table.

      :param str table: table name.
      :param str database: database name, optional.
      :return: ``list`` of :class:`Index` tuples.

      Example:

      .. code-block:: python

         print(db.get_indexes('entry'))
         # [Index(
         #      name='entry_public_list',
         #      sql='CREATE INDEX "entry_public_list" ...',
         #      columns=['timestamp'],
         #      unique=False,
         #      table='entry'),
         #  Index(
         #      name='entry_slug',
         #      sql='CREATE UNIQUE INDEX "entry_slug" ON "entry" ("slug")',
         #      columns=['slug'],
         #      unique=True,
         #      table='entry')]

   .. method:: get_columns(table, database=None)

      List of columns in the table.

      :param str table: table name.
      :param str database: database name to query, optional.
      :return: ``list`` of :class:`Column` tuples.

      Example:

      .. code-block:: python

         print(db.get_columns('entry'))
         # [Column(
         #      name='id',
         #      data_type='INTEGER',
         #      null=False,
         #      primary_key=True,
         #      table='entry',
         #      default=None),
         #  Column(
         #      name='title',
         #      data_type='TEXT',
         #      null=False,
         #      primary_key=False,
         #      table='entry',
         #      default=None),
         #  ...]

   .. method:: get_primary_keys(table, database=None)

      Return a list of column names that comprise the table primary key, in
      key order.

      :param str table: table name.
      :param str database: database name to query, optional.
      :return: ``list`` of key column names.

      Example:

      .. code-block:: python

         print(db.get_primary_keys('entry'))
         # ['id']

   .. method:: get_foreign_keys(table, database=None)

      List of foreign-keys in the table.

      :param str table: table name.
      :param str database: database name to query, optional.
      :return: ``list`` of :class:`ForeignKey` tuples.

      Example:

      .. code-block:: python

         print(db.get_foreign_keys('entrytag'))
         # [ForeignKey(
         #      column='entry_id',
         #      dest_table='entry',
         #      dest_column='id',
         #      table='entrytag'),
         #  ...]

   .. method:: table_column_metadata(table, column, database=None)

      Provide full metadata for a column in a table.

      :param str table: table name.
      :param str column: column name.
      :param str database: database name to query, optional.
      :return: metadata for column.
      :rtype: :class:`ColumnMetadata`

      Example:

      .. code-block:: python

         db.table_column_metadata('entry', 'title')
         # ColumnMetadata(
         #    table='entry',
         #    column='title',
         #    datatype='TEXT',
         #    collation='BINARY',
         #    not_null=True,
         #    primary_key=False,
         #    auto_increment=False)

   .. method:: backup(dest, pages=None, name=None, progress=None, dest_name=None)

      Perform an online backup to the given destination :class:`Connection`.

      :param Connection dest: database to serve as destination for the backup.
      :param int pages: Number of pages per iteration. The default backs up
          all pages in a single step.
      :param str name: Name of source database (may differ if you used ATTACH
          DATABASE to load multiple databases). Defaults to "main".
      :param progress: Progress callback, called with three parameters: the
          number of pages remaining, the total page count, and whether the
          backup is complete.
      :param str dest_name: Name of database to write to on the destination
          connection. Defaults to "main".

      Example:

      .. code-block:: python

         master = connect('master.db')
         replica = connect('replica.db')

         # Backup the contents of master to replica.
         master.backup(replica)

      Progress example:

      .. code-block:: python

         master = connect('master.db')
         replica = connect('replica.db')

         def progress(remaining, total, is_complete):
             print(f'{remaining}/{total} pages remaining')

         # Backup the contents of master to replica.
         master.backup(replica, pages=10, progress=progress)

   .. method:: backup_to_file(filename, pages=None, name=None, progress=None, dest_name=None)

      Perform an online backup to the given destination file.

      :param str filename: database file to serve as destination for the backup.
      :param int pages: Number of pages per iteration. The default backs up
          all pages in a single step.
      :param str name: Name of source database (may differ if you used ATTACH
          DATABASE to load multiple databases). Defaults to "main".
      :param progress: Progress callback, called with three parameters: the
          number of pages remaining, the total page count, and whether the
          backup is complete.
      :param str dest_name: Name of database to write to in the destination
          file. Defaults to "main".

      Example:

      .. code-block:: python

         master = connect('master.db')

         # Backup the contents of master to replica.db.
         master.backup_to_file('replica.db')

   .. method:: serialize(name='main')

      Serialize the named database to an in-memory bytes object containing
      a valid SQLite database image.

      :param str name: database name to serialize. Defaults to ``'main'``.
      :return: serialized database image.
      :rtype: bytes
      :raises: :class:`OperationalError` if there is no database *name*.
      :raises: :class:`MemoryError` if SQLite cannot allocate the buffer.
      :raises: :class:`NotSupportedError` if SQLite is older than 3.36.0.

      The returned bytes are identical to what SQLite would write to disk
      for the same database, and are suitable for passing to
      :meth:`~Connection.deserialize` on another connection or for writing
      to a file.

      Example:

      .. code-block:: python

         # Build an in-memory database.
         src = connect(':memory:')
         src.execute('create table users (id integer primary key, name text)')
         src.executemany('insert into users (name) values (?)',
                         [('alice',), ('bob',), ('carol',)])

         # Snapshot the database as bytes.
         snapshot = src.serialize()

         # Write it to disk - it's a valid SQLite file.
         with open('users.db', 'wb') as f:
             f.write(snapshot)

         # Or load it into another connection (see deserialize).
         dest = connect(':memory:')
         dest.deserialize(snapshot)

   .. method:: deserialize(data, name='main')

      Replace the contents of the named database with the given serialized
      database image.

      :param data: bytes-like object containing a valid SQLite database
         image (as produced by :meth:`~Connection.serialize` or read from
         a SQLite database file).
      :type data: bytes, bytearray, or any buffer-protocol object
      :param str name: database name to replace. Defaults to ``'main'``.
         The target schema must be attached.
      :raises: :class:`OperationalError` if the connection has an active
         transaction, if the schema name is not attached, or if
         deserialization otherwise fails.
      :raises: :class:`ValueError` if ``data`` is empty.
      :raises: :class:`MemoryError` if SQLite cannot allocate the backing
         buffer.
      :raises: :class:`NotSupportedError` if SQLite is older than 3.36.0.

      The connection cannot have an active transaction when ``deserialize()``
      is called. If ``in_transaction`` is true, the call raises
      :class:`OperationalError` without modifying the database.

      .. note::

         ``deserialize()`` does **not** validate *data* at the time of the
         call. It installs the buffer as the database's backing store. If
         *data* is not a valid SQLite image, the first query that accesses
         the schema raises :class:`DatabaseCorruptError` with message
         ``file is not a database``.

      Example:

      .. code-block:: python

         # Load a database from a file into an in-memory connection for
         # fast querying.
         with open('users.db', 'rb') as f:
             data = f.read()

         db = connect(':memory:')
         db.deserialize(data)

         for row in db.execute('select name from users order by id'):
             print(row[0])

      Deserializing into an attached database:

      .. code-block:: python

         db = connect(':memory:')
         db.execute("attach ':memory:' as snapshot")
         db.deserialize(snapshot_bytes, name='snapshot')

         # Query the attached database.
         db.execute('select * from snapshot.users')

      Round-trip pattern:

      .. code-block:: python

         # Point-in-time snapshot.
         snapshot = db.serialize()

         # ... later, restore it ...
         db.deserialize(snapshot)

   .. method:: blob_open(table, column, rowid, read_only=False, database=None)

      Open a :class:`Blob` handle to an existing :abbr:`BLOB (Binary Large OBject)`.

      :param str table: table where blob is stored.
      :param str column: column where blob is stored.
      :param int rowid: id of row to open.
      :param bool read_only: open blob in read-only mode.
      :param str database: database name, optional.
      :return: a handle to access the BLOB data.
      :rtype: :class:`Blob`

      .. note::

         The blob size cannot be changed using the :class:`Blob` class.
         Use the SQL function ``zeroblob`` to create a blob with a fixed size.

      .. seealso:: :class:`Blob`

      Example:

      .. code-block:: python

         db.execute('create table register ('
                    'id integer primary key, '
                    'data blob not null)')

         # Create a row with a 16-byte empty blob.
         db.execute('insert into register (data) values (zeroblob(?))', (16,))
         rowid = db.last_insert_rowid()

         # Obtain a handle to access the BLOB.
         blob = db.blob_open('register', 'data', rowid)

         blob.write(b'abcdefgh')
         assert blob.tell() == 8

         blob.seek(2)
         print(blob.read(4))  # b'cdef'

         blob.close()  # Release the blob handle.

   .. method:: load_extension(name)

      Load an extension module from a shared library.

      :param str name: the path to the SQLite extension.
      :raises: :class:`OperationalError` if extension could not be loaded.
      :raises: :class:`NotSupportedError` if cysqlite was built without
         load-extension support.

      Example:

      .. code-block:: python

         # Load the closure table extension.
         db.load_extension('./closure.so')

   .. method:: create_function(fn, name=None, nargs=-1, deterministic=True)

      Create or remove a user-defined SQL function.

      :param fn:
          A callable that is called when the SQL function is invoked.
          The callable must return a type natively supported by SQLite. Set to
          ``None`` to remove an existing SQL function, in which case ``name``
          is required and ``nargs`` must match the original registration.
      :type fn: callback | None
      :param str name: name of the SQL function. If unspecified, the name of
          the Python function will be used.
      :param int nargs:
          The number of arguments the SQL function can accept. If ``-1``, it
          may take any number of arguments.
      :param bool deterministic:
          If ``True`` (the default), the created SQL function is marked as
          `deterministic <https://sqlite.org/deterministic.html>`_. SQLite may
          then factor calls out of inner loops, and the function can be used
          in indexes on expressions, CHECK constraints, generated columns,
          and partial-index ``WHERE`` clauses.

      Functions are automatically re-registered if the connection is closed and
      then re-opened.

      Example:

      .. code-block:: python

         def title_case(s):
             return s.title() if s else ''

         # Register our custom function.
         db.create_function(title_case)

         db.execute('select title_case(?)', ('heLLo wOrLd',)).fetchone()
         # ('Hello World',)

   .. method:: create_aggregate(agg, name=None, nargs=-1, deterministic=True)

      Create or remove a user-defined SQL aggregate function.

      :param agg:
          A class implementing the aggregate API. Must implement the following
          methods:

          * ``step()``: Add a row to the aggregate.
          * ``finalize()``: Return the final result of the aggregate as
            a type natively supported by SQLite.

          The number of arguments that the ``step()`` method must accept
          is controlled by *nargs*.

          Set to ``None`` to remove an existing SQL aggregate function.
      :type agg: class | None
      :param str name: name of the SQL aggregate function. If unspecified, the
          name of the Python class will be used.
      :param int nargs:
          The number of arguments the SQL aggregate function can accept.
          If ``-1``, it may take any number of arguments.
      :param bool deterministic:
          If ``True`` (the default), the created SQL function is marked as
          `deterministic <https://sqlite.org/deterministic.html>`_. SQLite may
          then factor calls out of inner loops, and the function can be used
          in indexes on expressions, CHECK constraints, generated columns,
          and partial-index ``WHERE`` clauses.

      Aggregates are automatically re-registered if the connection is closed and
      then re-opened.

      Examples:

      .. code-block:: python

         class MD5(object):
             def __init__(self):
                 self.md5 = hashlib.md5()

             def step(self, value):
                 self.md5.update(value)

             def finalize(self):
                 return self.md5.hexdigest()

         class Product(object):
             '''Like SUM() except calculates cumulative product.'''
             def __init__(self):
                 self.product = 1

             def step(self, value):
                 self.product *= value

             def finalize(self):
                 return self.product

         # Register our custom aggregates.
         db.create_aggregate(MD5, 'md5', 1)
         db.create_aggregate(Product)

   .. method:: create_window_function(agg, name=None, nargs=-1, deterministic=True)

      Create or remove a user-defined SQL window function.

      :param agg:
          A class implementing the window function API. Must implement the
          following methods:

          * ``step()``: Add a row to the aggregate.
          * ``inverse()``: Inverse of the ``step`` method.
          * ``value()``: Return the current value of the window function.
          * ``finalize()``: Return the final result of the window function as
            a type natively supported by SQLite.

          The number of arguments that the ``step()`` and ``inverse()`` methods
          must accept is controlled by *nargs*.

          Set to ``None`` to remove an existing SQL window function.
      :type agg: class | None
      :param str name: name of the SQL window function. If unspecified, the
          name of the Python class will be used.
      :param int nargs:
          The number of arguments the SQL window function can accept.
          If ``-1``, it may take any number of arguments.
      :param bool deterministic:
          If ``True`` (the default), the created SQL function is marked as
          `deterministic <https://sqlite.org/deterministic.html>`_. SQLite may
          then factor calls out of inner loops, and the function can be used
          in indexes on expressions, CHECK constraints, generated columns,
          and partial-index ``WHERE`` clauses.

      Window functions are automatically re-registered if the connection is
      closed and then re-opened.

      .. code-block:: python

         class MySum(object):
             def __init__(self):
                 self._value = 0

             def step(self, value):
                 self._value += value

             def inverse(self, value):
                 self._value -= value

             def value(self):
                 return self._value

             def finalize(self):
                 return self._value

         # Register our custom window function (roughly identical to SUM).
         db.create_window_function(MySum, 'mysum', 1)

   .. method:: create_collation(fn, name=None)

      Create a collation named *name* using the collating function *fn*.
      *fn* is passed two :class:`string <str>` arguments, and it should return
      an :class:`integer <int>`.

      * ``1`` if the first is ordered higher than the second
      * ``-1`` if the first is ordered lower than the second
      * ``0`` if they are ordered equal

      :param fn:
          A callable that is called when comparing values for ordering.
          Set to ``None`` to remove an existing collation, in which case
          ``name`` is required.
      :type fn: callback | None
      :param str name: name of the SQL collation. If unspecified, the name of
          the Python function will be used.

      Collations are automatically re-registered if the connection is closed and
      then re-opened.

      .. note::
          SQLite provides no way for a collating function to signal an error,
          so an exception raised by *fn* does not abort the query. The
          exception is available via :attr:`~Connection.callback_error`, and
          the query proceeds as if the values compared equal.

      The following example shows a reverse sorting collation:

      .. code-block:: python

         def collate_reverse(string1, string2):
             if string1 == string2:
                 return 0
             elif string1 < string2:
                 return 1
             else:
                 return -1

         db.create_collation(collate_reverse, 'reverse')

   .. method:: create_table_function(fn, name=None, columns=None, params=None)

      Register a plain callable as a table-valued virtual table. This is a
      shortcut for the full :class:`TableFunction` API. Instead of writing a
      subclass, pass a function or generator that yields rows.

      *fn* is called once per query and must return an iterable of rows. Each
      row is a :class:`tuple` (or :class:`list`) with one value per column.
      Exhausting the iterator ends the table.

      :param fn: the callable to expose. Each parameter in its signature
          becomes a hidden SQL column that may be supplied
          positionally in the FROM clause (``fn(1, 2)``) or as a ``WHERE``
          equality constraint. Parameters with a Python default are optional
          in SQL and fall back to the default, while parameters without a
          default are required. ``*args``/``**kwargs`` are not exposed.
      :param str name: SQL name for the function. Defaults to ``fn.__name__``.
      :param list columns: column names, or ``(name, type)`` 2-tuples.
          Required. May instead be set as a ``columns`` attribute on *fn*.
          Column names must not collide with the parameter names.
      :param list params: parameter names. Defaults to the names taken from
          ``fn``'s signature. Use this parameter to override.
      :returns: the generated :class:`TableFunction` subclass.

      .. code-block:: python

         def series(start, stop, step=1):
             i = start
             while i < stop:
                 yield (i,)
                 i += step

         db.create_table_function(series, columns=['value'])

         # step falls back to its default of 1:
         db.execute('SELECT value FROM series(0, 5)')  # 0, 1, 2, 3, 4
         db.execute('SELECT value FROM series(0, 10, 2)')  # 0, 2, 4, 6, 8

      An explicit SQL ``NULL`` for a parameter is passed to *fn* as ``None``
      (overriding its default). Omitting the parameter uses the Python default.
      Table functions are automatically re-registered if the connection is
      closed and re-opened.

      To build the subclass without registering it, e.g. to register the
      same function on several connections, use
      :meth:`TableFunction.from_function`.

   .. method:: table_function(name=None, columns=None, params=None)

      Decorator form of :meth:`create_table_function`. Registers the decorated
      callable on this connection and returns it unchanged.

      .. code-block:: python

         @db.table_function(columns=['value'])
         def series(start, stop, step=1):
             i = start
             while i < stop:
                 yield (i,)
                 i += step

         db.execute('SELECT value FROM series(0, 10, 2)')

   .. method:: commit_hook(fn)

      Register a callback to be executed whenever a transaction is committed
      on the current connection. The callback accepts no parameters.

      If the callback returns a truthy value or raises an exception, the
      ``COMMIT`` is converted into a ``ROLLBACK``. When the callback raises,
      the exception is additionally chained as ``__cause__`` on the error
      raised by the failed commit.

      :param fn: callable or ``None`` to clear the current hook.
      :type fn: callable | None

      Example:

      .. code-block:: python

          db = connect(':memory:')

          # Example that aborts all COMMITs between midnight and 12:59:59am.
          def on_commit():
              return datetime.now().hour == 0

          db.commit_hook(on_commit)

          # Clear the commit hook.
          db.commit_hook(None)

   .. method:: rollback_hook(fn)

      Register a callback to be executed whenever a transaction is rolled
      back on the current connection. The callback accepts no parameters and
      the return value is ignored.

      :param fn: callable or ``None`` to clear the current hook.
      :type fn: callable | None

      Example:

      .. code-block:: python

          def on_rollback():
              logger.info('Rolling back changes')

          db.rollback_hook(on_rollback)

          # Clear the rollback hook.
          db.rollback_hook(None)

   .. method:: update_hook(fn)

      :param fn: callable or ``None`` to clear the current hook.
      :type fn: callable | None

      Register a callback to be executed whenever a row in a rowid table is
      inserted, updated or deleted. The callback should accept the following
      parameters:

      * ``query`` - the type of query, either INSERT, UPDATE or DELETE.
      * database name - the default database is named ``main``.
      * table name - name of table being modified.
      * rowid - the rowid of the row being modified.

      The callback's return value is ignored.

      Example:

      .. code-block:: python

         def on_update(query_type, dbname, table, rowid):
             # e.g. INSERT row 3 into table users.
             logger.info('%s row %s into table %s', query_type, rowid, table)

         db.update_hook(on_update)

   .. method:: authorizer(fn)

      :param fn: callable or ``None`` to clear the current authorizer.
      :type fn: callable | None

      Register an authorizer callback. Authorizer callbacks must accept 5
      parameters, which vary depending on the operation being checked.

      * op: operation code, e.g. :data:`SQLITE_INSERT`.
      * p1: operation-specific value, e.g. table name for :data:`SQLITE_INSERT`.
      * p2: operation-specific value.
      * p3: database name, e.g. ``"main"``.
      * p4: inner-most trigger or view responsible for the access attempt if
        applicable, else ``None``.

      See `sqlite authorizer documentation <https://www.sqlite.org/c3ref/c_alter_table.html>`_
      for description of authorizer codes and values for parameters p1 and p2.

      The authorizer callback must return one of:

      * :data:`SQLITE_OK`: allow operation.
      * :data:`SQLITE_IGNORE`: allow statement compilation but prevent
        the operation from occurring.
      * :data:`SQLITE_DENY`: prevent statement compilation.

      .. seealso:: :ref:`authorizer-flags`

      Only a single authorizer can be in place on a database connection at a time.

      Example:

      .. code-block:: python

         # Prevent any updates to the log table.
         def prevent_updating_log(op, p1, p2, p3, p4):
             if op == SQLITE_UPDATE and p1 == 'log':
                 return SQLITE_DENY
             return SQLITE_OK

         db.authorizer(prevent_updating_log)

         # raises AuthorizationError - not authorized (code=23).
         db.execute('update log set status=? where id=?', (0, 1))

   .. method:: trace(fn, mask=2, expand_sql=True)

      :param fn: callable or ``None`` to clear the current trace hook.
      :param int mask: mask of what types of events to trace. Default value
          corresponds to ``SQLITE_TRACE_PROFILE``.
      :param bool expand_sql: Pass callback the ``sqlite3_expanded_sql()``
          from ``sqlite3_stmt`` (expands bound parameters)

      Mask must consist of one or more of the following constants combined with
      bitwise-or:

      * :data:`SQLITE_TRACE_STMT`
      * :data:`SQLITE_TRACE_PROFILE`
      * :data:`SQLITE_TRACE_ROW`
      * :data:`SQLITE_TRACE_CLOSE`

      Register a trace hook. Trace callback must accept 4 parameters, which
      vary depending on the operation being traced:

      * event: type of event, e.g. ``SQLITE_TRACE_PROFILE``.
      * sid: memory address of statement (for ``SQLITE_TRACE_CLOSE``, ``sid=-1``).
      * sql: SQL string. If ``expand_sql`` then bound parameters will be
        expanded (for ``SQLITE_TRACE_CLOSE``, ``sql=None``).
      * ns: estimated number of nanoseconds the statement took to run (only
        ``SQLITE_TRACE_PROFILE``), else -1.

      ``SQLITE_TRACE_CLOSE`` is never delivered, because :meth:`~Connection.close`
      unregisters the trace hook first.

      See `sqlite3_trace_v2 <https://sqlite.org/c3ref/c_trace.html>`_ for
      more details on trace modes and parameters.

      Any return value from callback is ignored.

      Example:

      .. code-block:: python

         # Log every statement and how long it took.
         def log_query(event, sid, sql, ns):
             if event == SQLITE_TRACE_PROFILE:
                 ms = ns / 1_000_000
                 print(f'[{ms:.1f}ms] {sql}')

         # SQLITE_TRACE_PROFILE = 2 (the default mask).
         db.trace(log_query)

         db.execute('select * from users')
         # [0.1ms] select * from users

         # Remove the trace hook.
         db.trace(None)

   .. method:: progress(fn, n=1)

      :param fn: callable or ``None`` to clear the current progress handler.
      :type fn: callable | None
      :param int n: approximate number of VM instructions to execute between
        calls to the progress handler.

      Register a progress handler (``sqlite3_progress_handler``).

      Callback takes zero arguments and returns ``0`` to allow progress to
      continue or any non-zero value to interrupt progress.

      An exception raised by the callback does not interrupt the operation.
      The exception is recorded on :attr:`~Connection.callback_error` and the
      query proceeds.

      Example:

      .. code-block:: python

         def allow_interrupt():
             if halt_requested:
                 return 1  # Triggers an interrupt.
             return SQLITE_OK

         # Install our progress handler.
         db.progress(allow_interrupt)

         # Begin a very long database operation, allow the user to interrupt.
         try:
             with db.atomic():
                 db.execute(...)
         except OperationalError:
             # e.g. OperationalError: interrupted, code=9
             print('Query was interrupted.')

         # Remove the progress handler.
         db.progress(None)

   .. method:: set_busy_handler(timeout=5.0)

      :param float timeout: seconds to retry acquiring write lock before raising
          a :class:`OperationalError` when table is locked.

      Register a custom busy-handler that introduces jitter to help prevent
      multiple concurrent executions from sleeping and blocking in lock-step.
      Also retries more frequently than the standard implementation.

      This is recommended over the default busy timeout for applications with
      high write concurrency.

      Example:

      .. code-block:: python

         db = connect('app.db')
         db.pragma('journal_mode', 'wal')

         # Replace the default busy timeout with the aggressive busy handler.
         db.set_busy_handler(timeout=10.0)

         # Now concurrent writers will use jittered retries, reducing lock
         # contention.

   .. method:: enable_load_extension(enabled=True)

      :param bool enabled: Enable or disable the SQLite builtin ``load_extension`` function.

   .. method:: optimize(debug=False, run_tables=True, set_limit=True, check_table_sizes=False, dry_run=False)

      :param bool debug: debug-mode, do not actually perform any optimizations,
         instead return one line of text for each optimization that would have
         been done.
      :param bool run_tables: run ANALYZE on tables that might benefit from it.
      :param bool set_limit: when running ANALYZE set a temporary analysis
         limit to prevent excess run-time.
      :param bool check_table_sizes: check size of all tables, not just those
         that have been recently used, to see if any would benefit from ANALYZE.
      :param bool dry_run: see all optimizations that would have been
         performed without doing them.

      Wrapper around ``PRAGMA optimize``.

      See `optimize documentation <https://www.sqlite.org/pragma.html#pragma_optimize>`_.

      Example:

      .. code-block:: python

         db = connect('app.db')

         # Preview what optimizations would be performed.
         for row in db.optimize(dry_run=True):
             print(row)

         # Run optimizations (typically called before closing the db).
         db.optimize()

         db.close()

   .. method:: attach(filename, name)

      :param str filename: database filename.
      :param str name: name for attached database.
      :raises: :class:`OperationalError` if database could not be attached.

      Example:

      .. code-block:: python

         db.attach('/path/to/secondary.db', 'secondary')

         curs = db.execute('select * from secondary.some_table')

   .. method:: detach(name)

      :param str name: name of attached database to disconnect.
      :raises: :class:`OperationalError` if database not attached.

      Example:

      .. code-block:: python

         db.detach('secondary')

   .. method:: database_list()

      :return: ``list`` of ``(name, filename)`` tuples for all databases
         active on the connection.

      Example:

      .. code-block:: python

         db = connect('app.db')

         print(db.database_list())
         # [('main', '/path/to/app.db')]

         db.attach('/path/to/logs.db', 'logs')
         print(db.database_list())
         # [('main', '/path/to/app.db'), ('logs', '/path/to/logs.db')]

   .. method:: set_main_db_name(name)

      :param str name: new name for main database.

      Rename the main database schema. After calling this, queries must use
      the new name when qualifying tables.

      Example:

      .. code-block:: python

         db = connect('app.db')
         db.set_main_db_name('appdb')

         # The main database is now called 'appdb' instead of 'main'.
         print(db.database_list())
         # [('appdb', '/path/to/app.db')]

         # Qualified queries use the new name.
         db.execute('select * from appdb.users')

   .. method:: set_autocheckpoint(n)

      :param int n: number of WAL frames between auto-checkpoints. Set to ``0``
         to disable automatic checkpointing.

      Configure the WAL auto-checkpoint interval. After a commit that leaves
      *n* or more frames in the WAL, a passive checkpoint is run automatically.

      Example:

      .. code-block:: python

         db = connect('app.db')
         db.pragma('journal_mode', 'wal')

         # Checkpoint every 500 frames instead of the default 1000.
         db.set_autocheckpoint(500)

         # Disable auto-checkpointing (manage it manually).
         db.set_autocheckpoint(0)

   .. method:: checkpoint(full=False, truncate=False, restart=False, name=None)

      Perform a WAL checkpoint. By default will use ``SQLITE_CHECKPOINT_PASSIVE``.

      :param bool full: use ``SQLITE_CHECKPOINT_FULL`` - wait for writers then
         checkpoint.
      :param bool truncate: use ``SQLITE_CHECKPOINT_TRUNCATE`` - like restart,
         but also truncates the WAL file.
      :param bool restart: use ``SQLITE_CHECKPOINT_RESTART`` - like full, but
         also waits for readers.
      :param str name: database name to checkpoint, optional.
      :return: a tuple of ``(wal_size, checkpointed_pages)``.
      :raises: :class:`ValueError` if more than one of ``full``, ``truncate``,
         or ``restart`` is specified.

      See `sqlite3_wal_checkpoint_v2 <https://sqlite.org/c3ref/wal_checkpoint_v2.html>`_
      for details on the parameters and their behavior.

      Example:

      .. code-block:: python

         db = connect('app.db')
         db.pragma('journal_mode', 'wal')

         # ... perform writes ...

         # Passive checkpoint (does not block readers or writers).
         wal_size, checkpointed = db.checkpoint()

         # Full checkpoint (waits for writers, then checkpoints all frames).
         wal_size, checkpointed = db.checkpoint(full=True)

         # Truncate (checkpoint and then truncate the WAL file to zero bytes).
         db.checkpoint(truncate=True)

   .. method:: set_load_extension(enabled)
   .. method:: get_load_extension()

      Enable or disable run-time loadable extensions via the C APIs.

   .. method:: set_foreign_keys_enabled(enabled)
   .. method:: get_foreign_keys_enabled()

      Enable or disable foreign-key constraint enforcement. Many builds of
      SQLite do not ship with foreign-key constraints enabled by default.

      Example:

      .. code-block:: python

         db = connect(':memory:')

         # Check current state.
         print(db.get_foreign_keys_enabled())  # 0 (disabled by default)

         # Enable foreign key enforcement.
         db.set_foreign_keys_enabled(1)

         db.execute('create table parent (id integer primary key)')
         db.execute('create table child (id integer primary key, '
                    'pid references parent(id))')

         db.execute('insert into parent (id) values (1)')
         db.execute('insert into child (id, pid) values (1, 1)')  # OK.
         db.execute('insert into child (id, pid) values (2, 99)')
         # ForeignKeyIntegrityError: FOREIGN KEY constraint failed.

   .. method:: set_triggers_enabled(enabled)
   .. method:: get_triggers_enabled()

      Enable or disable triggers from being executed.

   .. method:: db_config(op, setting=None)

      :param int op: ``SQLITE_DBCONFIG_`` constant.
      :param int setting: New value for setting or ``None`` to query
         the current value without changing it.
      :return: current value of the setting after the call.
      :rtype: int

      Interface to ``sqlite3_db_config()``.

      Example:

      .. code-block:: python

         # Query current state of foreign keys without changing it.
         current = db.db_config(SQLITE_DBCONFIG_ENABLE_FKEY)

         # Enable defensive mode (prevents direct writes to internal
         # schema tables).
         db.db_config(SQLITE_DBCONFIG_DEFENSIVE, 1)

   .. method:: setlimit(category, limit)
               getlimit(category)

      Set or get the value of a run-time limit. Limits are defined by the
      :ref:`limit-constants`.

      See `sqlite3 run-time limit categories <https://www.sqlite.org/c3ref/c_limit_attached.html#sqlitelimitattached>`_
      for details.

      Example:

      .. code-block:: python

         # Get the current maximum SQL length.
         max_sql = db.getlimit(SQLITE_LIMIT_SQL_LENGTH)
         print(f'Max SQL length: {max_sql}')

         # Restrict the maximum number of attached databases to 3.
         old = db.setlimit(SQLITE_LIMIT_ATTACHED, 3)
         print(f'Previous limit was: {old}')

   .. method:: file_control(op, val, name=None)

      :param int op: ``SQLITE_FCNTL_`` constant.
      :param int val: Value for operation.
      :param str name: optional name for database to apply fcntl to.
      :return: value returned by the file-control operation.
      :rtype: int

      Interface to ``sqlite3_file_control()``.

      Example:

      .. code-block:: python

         # Enable persistent WAL mode (WAL file is not deleted on close).
         db.file_control(SQLITE_FCNTL_PERSIST_WAL, 1)

         # Get the data version (changes whenever the db is modified).
         version = db.file_control(SQLITE_FCNTL_DATA_VERSION, 0)
         print(f'Data version: {version}')


Schema metadata
---------------

Namedtuples returned by the introspection methods, defined in
``cysqlite.metadata``.

.. class:: Column(name, data_type, null, primary_key, table, default)

   Returned by :meth:`Connection.get_columns`.

.. class:: Index(name, sql, columns, unique, table)

   Returned by :meth:`Connection.get_indexes`.

.. class:: ForeignKey(column, dest_table, dest_column, table)

   Returned by :meth:`Connection.get_foreign_keys`.

.. class:: View(name, sql)

   Returned by :meth:`Connection.get_views`.

.. class:: ColumnMetadata(table, column, datatype, collation, not_null, \
                          primary_key, auto_increment)

   Returned by :meth:`Connection.table_column_metadata`.


Cursor
------

.. class:: Cursor(conn)

   Cursors are created by calling :meth:`Connection.cursor` or by executing a
   query with :meth:`Connection.execute`.

   :param Connection conn: connection the cursor is bound to.

   .. attribute:: row_factory

      Factory for creating row instances from query results, e.g. :class:`Row`.
      Uses the value from the :attr:`Connection.row_factory` by default.

      Example:

      .. code-block:: python

         cursor = db.cursor()
         cursor.row_factory = cysqlite.Row
         cursor.execute('SELECT * FROM users')
         for row in cursor:
             print(row['name'])  # Access by column name

   .. method:: execute(sql, params=None)

      Execute the given *sql* and *params*.

      :param str sql: SQL query to execute.
      :param params: parameters for query (optional).
      :type params: tuple, list, sequence, dict, or ``None``.
      :return: self
      :rtype: :class:`Cursor`

      Example:

      .. code-block:: python

         curs = db.cursor()

         curs.execute('create table kv ("id" integer primary key, "key", "value")')

         # Iterate over results from a bulk-insert.
         curs.execute('insert into kv (key, value) values (?, ?), (?, ?) '
                      'returning id, key', ('k1', 'v1', 'k2', 'v2'))
         for (i, k) in curs:
             print(f'inserted {k} with id={i}')

         # Retrieve a single row result.
         curs.execute('select * from kv where id = :pk', {'pk': 1})
         row = curs.fetchone()
         print(f'retrieved row 1: {row}')

         # Empty result set.
         curs.execute('select * from kv where id = 0')
         assert curs.fetchone() is None
         assert curs.fetchall() == []

   .. method:: executemany(sql, seq_of_params)

      Execute the given *sql* repeatedly for each parameter group in *seq_of_params*.

      Queries executed by :meth:`~Cursor.executemany` must not return any
      result rows, or this will result in an :class:`OperationalError`.

      :param str sql: SQL query to execute.
      :param seq_of_params: iterable of parameters.
      :type seq_of_params: sequence of tuple, list, sequence, dict, or ``None``.
      :return: self
      :rtype: :class:`Cursor`

      Example:

      .. code-block:: python

         curs = db.cursor()

         curs.execute('create table kv ("id" integer primary key, "key", "value")')

         curs.executemany('insert into kv (key, value) values (?, ?)',
                          [('k1', 'v1'), ('k2', 'v2'), ('k3', 'v3')])
         print(curs.lastrowid)  # 3.
         print(curs.rowcount)  # 3.

         curs.executemany('insert into kv (key, value) values (:k, :v)',
                          [{'k': 'k4', 'v': 'v4'}, {'k': 'k5', 'v': 'v5'}])
         print(curs.lastrowid)  # 5.
         print(curs.rowcount)  # 2.

   .. method:: executescript(sql)

      Execute the SQL statement(s) in *sql*.

      :param str sql: One or more SQL statements to execute in a script.
      :return: self
      :rtype: :class:`Cursor`

      Example:

      .. code-block:: python

         curs = db.cursor()
         curs.executescript("""
             begin;
             create table users (
                id integer not null primary key,
                name text not null,
                email text not null);
             create index users_email ON users (email);

             create table tweets (
                id integer not null primary key,
                content text not null,
                user_id integer not null references users (id),
                timestamp integer not null);

             commit;
         """)

   .. method:: __iter__()
               __next__()

      Cursors support the iterator protocol.

      Example:

      .. code-block:: python

         curs = db.execute('select username from users')
         for row in curs:
             print(row[0])

   .. method:: fetchone()

      Return the next row from the query result set. By default rows are
      returned as ``tuple``, but row type can be controlled by setting
      :attr:`Connection.row_factory`.

      If no results are available or cursor has been consumed returns ``None``.

      Example:

      .. code-block:: python

         curs = db.execute('select 1')
         print(curs.fetchone())  # (1,)
         print(curs.fetchone())  # None

   .. method:: fetchmany(size)

      Fetch up to ``size`` rows from the query result set. By default rows are
      returned as ``tuple``, but row type can be controlled by setting
      :attr:`Connection.row_factory`.

      If no results are available or cursor has been consumed returns ``[]``.

      Example:

      .. code-block:: python

         curs = db.execute('select 1 union select 2')
         print(curs.fetchmany(10))  # [(1,), (2,)]
         print(curs.fetchmany(10))  # []

   .. method:: fetchall()

      Fetch all rows from the query result set. By default rows are returned as
      ``tuple``, but row type can be controlled by setting
      :attr:`Connection.row_factory`.

      If no results are available or cursor has been consumed returns ``[]``.

      Example:

      .. code-block:: python

         curs = db.execute('select 1 union select 2')
         print(curs.fetchall())  # [(1,), (2,)]
         print(curs.fetchall())  # []

   .. method:: scalar()

      Fetch a single scalar value from the query result set. If no results are
      available or cursor has been consumed returns ``None``.

      Example:

      .. code-block:: python

         curs = db.execute('select 1')
         print(curs.scalar())  # 1
         print(curs.scalar())  # None

   .. method:: close()

      Close the cursor and release associated resources.

      .. note::

         It is not necessary to explicitly close a cursor. Cursors will be
         closed during garbage collection automatically.

   .. method:: columns()

      Return a list of the names of columns in the result data.

   .. attribute:: description

      Return a DB-API style description of the row-data for the current query.
      cysqlite returns a tuple of tuples containing the individual column names
      for the query.

   .. attribute:: lastrowid

      Return the last-inserted rowid for the cursor.

   .. attribute:: rowcount

      Return the count of rows modified by the last operation. Returns ``-1``
      for queries that do not modify data.

      For DML statements with a ``RETURNING`` clause, ``rowcount`` is updated
      incrementally as the result set is stepped. It reflects the final
      affected-row count only after the cursor has been fully drained (via
      :meth:`fetchall`, iteration to completion, or exhausting
      :meth:`fetchmany`). Reading ``rowcount`` mid-iteration is safe but may
      report a partial count. The exact pre-drain value depends on the SQLite
      query plan and should not be relied on.

   .. method:: __enter__()
               __exit__(exc_type, exc_val, exc_tb)

      Use a cursor as a context-manager. On exit, the cursor is closed.

      Example:

      .. code-block:: python

         with db.cursor() as curs:
             curs.execute('select * from users where active = 1')
             for row in curs:
                 print(row)

         # Cursor is now closed.

Row Factories
-------------

.. class:: Row(cursor, data)

   :param Cursor cursor:
   :param tuple data:

   Row class compatible with ``sqlite3.Row``, intended to be
   used with :attr:`Connection.row_factory` or :attr:`Cursor.row_factory`.
   Supports the following access patterns:

   * Item lookup using column indices.
   * Dict lookup using column names.
   * Attribute access using attribute names.

   Additionally supports dict-like interface methods.

   .. method:: __len__()
               __eq__()
               __hash__()
               __contains__()
               get(key, default=None)
               keys()
               values()
               items()
               as_dict()

   Example:

   .. code-block:: python

      db = cysqlite.connect(':memory:')
      db.row_factory = cysqlite.Row

      db.execute('create table users (id integer primary key, '
                 'username text, active integer)')
      db.execute('insert into users values (?, ?, ?)', (1, 'charles', 1))

      row = db.execute('select * from users').fetchone()

      # repr shows all columns and values.
      print(row)
      # <Row(id=1, username='charles', active=1)>

      # Access by attribute name, column name, or index.
      print(row.username)    # 'charles'
      print(row['active'])   # 1
      print(row[0])          # 1

      # Iterate over values.
      print(list(row))       # [1, 'charles', 1]

      # Dict-like interface.
      print(row.keys())      # ['id', 'username', 'active']
      print(row.as_dict())   # {'id': 1, 'username': 'charles', 'active': 1}

      # Test membership and safe access.
      print('username' in row)        # True
      print(row.get('email', 'n/a'))  # 'n/a'

      # Rows are usable in sets and as dict keys.
      seen = set()
      for row in db.execute('select * from users'):
          seen.add(row)


.. function:: dict_factory(cursor, data)

   :param Cursor cursor:
   :param tuple data:

   Row factory that returns rows as dicts, to be used with :attr:`Connection.row_factory`
   or :attr:`Cursor.row_factory`.


Blob
----

.. class:: Blob(conn, table, column, rowid, read_only=False, database=None)

   Open a blob handle, stored in the given table/column/row, for incremental
   I/O. To allocate storage for new data, you can use the SQL ``zeroblob(n)``
   function, where *n* is the desired size in bytes.

   :param conn: :class:`Connection` instance.
   :param str table: Name of table being accessed.
   :param str column: Name of column being accessed.
   :param int rowid: Primary-key of row being accessed.
   :param bool read_only: Prevent any modifications to the blob data.
   :param str database: Name of database containing table, optional.

   .. note:: ``Blob`` implements ``io.RawIOBase``.

   Example:

   .. code-block:: python

      db = connect(':memory:')
      db.execute('create table raw_data (id integer primary key, data blob)')

      # Allocate 100MB of space for writing a large file incrementally:
      db.execute('insert into raw_data (data) values (zeroblob(?))',
                 (1024 * 1024 * 100,))
      rowid = db.last_insert_rowid()

      # Now we can open the row for incremental I/O:
      blob = Blob(db, 'raw_data', 'data', rowid)

      # Read from the file and write to the blob in chunks of 4096 bytes.
      while True:
          data = file_handle.read(4096)
          if not data:
              break
          blob.write(data)

      bytes_written = blob.tell()
      blob.close()

   .. property:: closed

      Whether the blob handle is closed.

   .. method:: read(size=-1)

      :param int size: Only read up to *size* bytes from current position in file.
      :return: Blob data
      :rtype: bytes

      Read up to *size* bytes from the current position in the blob file. If
      *size* is less than zero, the rest of the blob will be read.

   .. method:: seek(offset, whence=0)

      :param int offset: Seek to the given offset in the file.
      :param int whence: Seek relative to the specified frame of reference.

      Values for ``whence``:

      * ``0``: beginning of file
      * ``1``: current position
      * ``2``: end of file

      Attempts to seek beyond the start or end of the file raise ``ValueError``.

   .. method:: tell()

      Return current offset within the file.

   .. method:: write(data)

      :param buffer data: Data to be written: buffer (e.g. ``bytes``,
         ``bytearray``, ``memoryview``) or ``str`` (will be encoded as UTF8)
      :return: Number of bytes written.
      :rtype: int

      Writes the given data, starting at the current position in the file. If
      the data is too large for the blob to store, raises ``ValueError``.

   .. method:: __len__()

      Return the length of the blob.

   .. method:: close()

      Close the file and free associated resources.

   .. method:: reopen(rowid)

      :param int rowid: Primary key of row to open.

      If a blob has already been opened for a given table/column, you can use
      the :meth:`~Blob.reopen` method to re-use the same :class:`Blob`
      object for accessing multiple rows in the table.

      Example:

      .. code-block:: python

         db.execute('create table chunks (id integer primary key, data blob)')
         for i in range(3):
             db.execute('insert into chunks (data) values (zeroblob(16))')

         blob = db.blob_open('chunks', 'data', 1)
         blob.write(b'data for row 1!!')

         # Re-use the same handle for a different row.
         blob.reopen(2)
         blob.write(b'data for row 2!!')

         blob.reopen(3)
         blob.write(b'data for row 3!!')

         blob.close()

   .. method:: readline(size=-1)

      :param int size: Maximum number of bytes to read.
      :return: Line of data from the current offset.
      :rtype: bytes

   .. method:: readlines(hint=-1)

      :param int hint: Stop reading lines once this many bytes have been read.
      :return: Lines of data from the current offset.
      :rtype: list

   .. method:: readall()

      Read entire blob from the current position to the end.

   .. method:: readinto(b)

      :param buffer b: Read contents of blob into the given writeable buffer.
      :return: Number of bytes read.
      :rtype: int

   .. method:: writelines(lines)

      :param lines: any sequence of lines to write.
      :return: Number of bytes written
      :rtype: int

   .. method:: __iter__()

      Allow iteration over the lines of data in the blob.

   .. method:: __enter__()
               __exit__(exc_type, exc_val, exc_tb)

      Allow the blob to be used as a context-manager, closing when the wrapped
      block exits.

      Example:

      .. code-block:: python

         db.execute('insert into raw_data (data) values (zeroblob(?))', (64,))
         rowid = db.last_insert_rowid()

         with db.blob_open('raw_data', 'data', rowid) as blob:
             blob.write(b'hello ')
             blob.write(b'world!')

         # blob is now closed.

   .. method:: __getitem__(key)
               __setitem__(key, value)

      :param key: an integer index or a ``slice``.

      Read or write to the given index/slice. Indexing returns a single byte
      as an integer (0-255). Slicing returns ``bytes``.

      Example:

      .. code-block:: python

         blob = db.blob_open('raw_data', 'data', rowid)
         blob.write(b'ABCDEFGH')

         # Read a single byte (returns an int).
         print(blob[0])     # 65 (ord('A'))

         # Read a slice (returns bytes).
         print(blob[0:4])   # b'ABCD'

         # Write a single byte.
         blob[0] = ord('Z')

         # Write a slice (must be exact same length).
         blob[4:8] = b'wxyz'

         print(blob[0:8])   # b'ZBCDwxyz'
         blob.close()


Transaction Wrappers
--------------------

.. class:: Atomic(conn, lock=None)

   Context-manager or decorator implementation for :meth:`Connection.atomic`.
   Uses a transaction at the outermost level and savepoints for nested calls.

   .. method:: __enter__()

      Begin the transaction or savepoint.

   .. method:: __exit__(exc_type, exc_val, exc_tb)

      Commit the transaction or savepoint if exiting cleanly. If an unhandled
      exception occurred, roll back.

   .. method:: __call__(fn)

      Decorate the wrapped function with a transaction or savepoint. Equivalent
      to:

      .. code-block::

         @db.atomic()
         def modify_data():
             ...

         def modify_data():
             with db.atomic():
                 ...

   .. method:: commit()

      Explicitly commit the transaction/savepoint. A new transaction/savepoint
      will begin automatically.

   .. method:: rollback()

      Explicitly roll back the transaction/savepoint. A new transaction/savepoint
      will begin automatically.


.. class:: Transaction(conn, lock=None)

   Context-manager or decorator implementation for :meth:`Connection.transaction`.
   Same API as :class:`Atomic`.


.. class:: Savepoint(conn, sid=None)

   Context-manager or decorator implementation for :meth:`Connection.savepoint`.
   Same API as :class:`Atomic`.


TableFunction
-------------

Implement a user-defined table-valued function. Unlike :meth:`Connection.create_function`
or :meth:`Connection.create_aggregate`, which return a single scalar value, a
table-valued function can return any number of rows of tabular data.

.. note::
   To expose a plain function or generator without writing a subclass, use the
   :meth:`Connection.create_table_function` shortcut (or the
   :meth:`Connection.table_function` decorator). Subclass :class:`TableFunction`
   directly when you need writable tables, ``with_rowid``, or full control over
   the per-query lifecycle.

Example read-only :class:`TableFunction`:

.. code-block:: python

   from cysqlite import TableFunction

   class Series(TableFunction):
       name = 'series'  # Specify name - if empty class name is used.

       # Name of columns in each row of generated data.
       columns = ['value']

       # Name of parameters the function may be called with.
       params = ['start', 'stop', 'step']

       def initialize(self, start=0, stop=None, step=1):
           """
           Table-functions declare an initialize() method, which is
           called with whatever arguments the user has called the
           function with.
           """
           self.start = self.current = start
           self.stop = stop or float('Inf')
           self.step = step

       def iterate(self, idx):
           """
           Iterate is called repeatedly by the SQLite database engine
           until the required number of rows has been read **or** the
           function raises a `StopIteration` signalling no more rows
           are available.
           """
           if self.current > self.stop:
               raise StopIteration

           ret, self.current = self.current, self.current + self.step
           return (ret,)

   # Register the table-function with our database.
   db = connect(':memory:')
   Series.register(db)

   # Usage:
   cursor = db.execute('select * from series(?, ?, ?)', (0, 5, 2))
   for row in cursor:
       print(row)
   # (0,)
   # (2,)
   # (4,)

Example :class:`TableFunction` that supports INSERT/UPDATE/DELETE queries:

.. code-block:: python

   class MemStore(TableFunction):
       """
       In-memory key/value store exposed as a virtual-table.
       """
       name = 'memstore'
       columns = [
           ('id', 'INTEGER'),
           ('key', 'TEXT'),
           ('value', 'TEXT')]
       params = []
       with_rowid = True  # iterate() must return (rowid, (row tuple)).

       _data = {}
       _next_id = 1

       def initialize(self, **filters):
           pass

       def iterate(self, idx):
           keys = sorted(self._data)
           if idx >= len(keys):
               raise StopIteration

           rowid = keys[idx]
           row = self._data[rowid]

           # Return a 2-tuple of (rowid, row-data) to specify rowid explicitly.
           return (rowid, (row['id'], row['key'], row['value']))

       def insert(self, rowid, values):
           # rowid might be None, so we auto-generate
           if rowid is None:
               rowid = self._next_id
               MemStore._next_id += 1
           else:
               rowid = int(rowid)
               if rowid >= MemStore._next_id:
                   MemStore._next_id = rowid + 1

           if len(values) < 3:
               raise ValueError('Expected 3 values, got %s' % len(values))

           u_rowid, key, value = values
           self._data[rowid] = {
               'id': int(u_rowid) if u_rowid is not None else rowid,
               'key': str(key) if key is not None else key,
               'value': str(value) if value is not None else value,
           }

           return rowid

       def update(self, old_rowid, new_rowid, values):
           old_rowid = int(old_rowid)
           new_rowid = int(new_rowid)

           if old_rowid not in self._data:
               raise ValueError('Row %s not found' % old_rowid)

           if len(values) < 3:
               raise ValueError('Expected 3 values, got %s' % len(values))

           uid, key, value = values
           if uid:
               new_rowid = uid

           if old_rowid != new_rowid:
               # User updated rowid, move data.
               self._data[new_rowid] = self._data.pop(old_rowid)
               rowid = new_rowid
           else:
               rowid = old_rowid

           if uid:
               self._data[rowid]['id'] = int(uid)
           if key is not None:
               self._data[rowid]['key'] = key
           if value is not None:
               self._data[rowid]['value'] = value

       def delete(self, rowid):
           rowid = int(rowid)
           if rowid not in self._data:
               raise ValueError('Row %s not found' % rowid)
           del self._data[rowid]

   # Register the table-function with our database.
   db = connect(':memory:')
   MemStore.register(db)

   # Usage:
   db.execute('insert into memstore (id, key, value) values (?, ?, ?)',
              (1, 'k1', 'v1'))
   db.execute('insert into memstore (key, value) values (?, ?), (?, ?)',
              ('k2', 'v2', 'k3', 'v3'))

   assert db.last_insert_rowid() == 3

   for row in db.execute('select * from memstore where value != ?', ('v2',)):
       print(row)

   # (1, 'k1', 'v1')
   # (3, 'k3', 'v3')

   db.execute('update memstore set value = ? where key = ?', ('v2y', 'k2'))
   db.execute('update memstore set value = value || ?', ('z',))

   for row in db.execute('select * from memstore'):
       print(row)

   # (1, 'k1', 'v1z')
   # (2, 'k2', 'v2yz')
   # (3, 'k3', 'v3z')

   db.execute('delete from memstore where key = ?', ('k2',))
   assert db.changes() == 1

   db.execute('update memstore set id = ? where id = ?', (4, 3))
   assert db.changes() == 1

   db.execute('delete from memstore where key = ?', ('not-here',))
   assert db.changes() == 0

   for row in db.execute('select * from memstore'):
       print(row)

   # (1, 'k1', 'v1z')
   # (4, 'k3', 'v3z')

   print(MemStore._data)
   # {1: {'id': 1, 'key': 'k1', 'value': 'v1z'},
   #  4: {'id': 4, 'key': 'k3', 'value': 'v3z'}}


.. note::
   A :class:`TableFunction` must be registered with a database connection
   before it can be used.

.. class:: TableFunction

   :class:`TableFunction` implementations must provide the ``columns``
   attribute and implement two methods, described below.

   .. attribute:: columns

      A list containing the names of the columns for the data returned by the
      function. For example, a function that is used to split a string on a
      delimiter might specify 3 columns: ``[substring, start_idx, end_idx]``.

      To specify data-types for your columns, you can specify a list of
      2-tuples of ``(column name, type)``, e.g.:

      .. code-block:: python

         columns = [('key', 'text'), ('data', 'blob')]

   .. attribute:: params

      The names of the parameters the function may be called with. All
      parameters, including optional parameters, should be listed. For
      example, a function that is used to split a string on a delimiter might
      specify 2 params: ``[string, delimiter]``.

   .. attribute:: name

      Optional - specify the name for the table function. If not provided,
      name will be taken from the class name.

   .. attribute:: with_rowid

      Optional, default ``False`` - specify rowid for each row returned.
      Rows returned by the ``iterate()`` method must be of form
      ``(rowid, (row, data, ...))``.

   .. attribute:: print_tracebacks

      Optional, default ``False`` - when ``True``, print a full traceback
      for any errors that occur in the table-function's callback methods.

   .. method:: initialize(**parameter_values)

       :param parameter_values: Parameters the function was called with.
       :returns: No return value.

       The ``initialize`` method is called to initialize the table function
       with the parameters the user specified when calling the function.

   .. method:: iterate(idx)

       :param int idx: 0-based index of the row being requested.
       :returns: A tuple of row data corresponding to the columns named
           in the :attr:`~TableFunction.columns` attribute.

           When :attr:`TableFunction.with_rowid` is ``True``, must return a
           2-tuple of ``(rowid, (row, data, here))``.
       :raises StopIteration: To signal that no more rows are available.

       This function is called repeatedly and returns successive rows of data.
       The function may terminate before all rows are consumed (especially if
       the user specified a ``LIMIT`` on the results). Alternatively, the
       function can signal that no more data is available by raising a
       ``StopIteration`` exception.

   .. method:: insert(rowid, values)

      :param int rowid: rowid for inserted data, may be ``None``.
      :param list values: values to be inserted.
      :return: rowid of new data.
      :rtype: int

      Handle INSERT into the virtual table.

      If omitted, the virtual table will not support INSERT queries.

   .. method:: update(old_rowid, new_rowid, values)

      :param int old_rowid: rowid for data being updated.
      :param int new_rowid: new rowid for data (usually same as old_rowid).
      :param list values: values to be updated.
      :return: no return value.

      Handle UPDATE of a row in the virtual table.

      If omitted, the virtual table will not support UPDATE queries.

   .. method:: delete(rowid)

      :param int rowid: rowid to be deleted.
      :return: no return value.

      Handle DELETE of a row in the virtual table.

      If omitted, the virtual table will not support DELETE queries.

   .. classmethod:: from_function(fn, name=None, columns=None, params=None)

       :param fn: callable returning an iterable of row tuples.
       :param str name: SQL name for the function, defaults to ``fn.__name__``.
       :param list columns: column names, or ``(name, type)`` 2-tuples.
       :param list params: parameter names, defaults to ``fn``'s signature.
       :returns: a new :class:`TableFunction` subclass wrapping *fn*.

       Build a table function from a plain callable without registering it.
       :meth:`Connection.create_table_function` is this plus
       :meth:`~TableFunction.register`. See it for the full parameter
       semantics. Use ``from_function`` directly to register the same
       function on more than one connection.

   .. classmethod:: register(conn)

       :param Connection conn: Connection to register table function.

       Register the table function with the :class:`Connection`. Table-valued
       functions **must** be registered before they can be used in a query.
       Table functions are automatically re-registered if the connection is
       closed and then re-opened.

       Example:

       .. code-block:: python

           class MyTableFunction(TableFunction):
               name = 'my_func'
               # ... other attributes and methods ...

           db = connect(':memory:')

           MyTableFunction.register(db)

Helpers
-------

.. function:: rank_bm25(...)

   `Okapi BM25 <https://en.wikipedia.org/wiki/Okapi_BM25>`_ ranking algorithm
   for use with SQLite full-text search extensions (FTS4 only).

   Parameters are opaque as function is intended to be called with the output
   of the SQLite `matchinfo(table, 'pcnalx')` function, which provides the
   required metadata needed to rank the search results.

   .. warning::
        You must specify ``'pcnalx'`` as the output format for ``matchinfo()``
        to ensure that the statistics are read from the index correctly.

   Usage:

   .. code-block:: python

      # Create an FTS4 virtual table to search.
      db.execute('create virtual table search using fts4 '
                 '(title, content, tokenize="porter")')

      # Insert sample data into search index.
      db.execute(
          'insert into search (docid, title, content) values (?, ?, ?)',
          (1, 'some title', 'text I wish to search'))

      # Register the bm25 rank function.
      db.create_function(rank_bm25)

      # Perform search and rank results using BM25. The title will be
      # weighted as 2x more important than the body content, for example.
      # Search results are returned sorted most-relevant first.
      curs = db.execute("""
          select docid, title,
                 rank_bm25(matchinfo(search, ?), ?, ?) as score
          from search where search match ?
          order by score""",
          ('pcnalx', 2.0, 1.0, search_query))

      for docid, title, score in curs:
          print('Document "%s" matched - score %s' % (title, score))

      # No weighting, both columns equally scored. Results returned
      # most-relevant first.
      curs = db.execute("""
          select docid, title,
                 rank_bm25(matchinfo(search, ?)) as score
          from search where search match ?
          order by score""",
          ('pcnalx', search_query))

      for docid, title, score in curs:
          print('Document "%s" matched - score %s' % (title, score))

.. function:: rank_lucene(...)

   Works similarly to :func:`rank_bm25` but uses a slightly different algorithm
   derived from Lucene. See :func:`rank_bm25` for a usage example.

.. function:: levenshtein_dist(a, b)

   C implementation of `Levenshtein Distance <https://en.wikipedia.org/wiki/Levenshtein_distance>`_
   algorithm for comparing similarity of two strings.

   Usage:

   .. code-block:: python

      db = connect(':memory:')

      db.create_function(levenshtein_dist, 'levdist')

      print(db.execute_scalar(
          'select levdist(?, ?)',
          ('cysqlite', 'cyqslite')))
      # 2.

.. function:: damerau_levenshtein_dist(a, b)

   C implementation of `Damerau Levenshtein Distance <https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance>`_
   algorithm for comparing similarity of two strings.

   Usage:

   .. code-block:: python

      db = connect(':memory:')

      db.create_function(damerau_levenshtein_dist, 'dlevdist')

      print(db.execute_scalar(
          'select dlevdist(?, ?)',
          ('cysqlite', 'cyqslite')))
      # 1.

.. class:: median()

   C implementation of an **aggregate** and **window** function that calculates
   the median of a sequence of values.

   Usage:

   .. code-block:: python

      db = connect(':memory:')

      db.create_aggregate(median)
      db.create_window_function(median)

      med = db.execute('select median(salary) from employees').scalar()

      # Get the employee salaries along w/median salary for their dept.
      curs = db.execute("""
          select
            department,
            employee,
            salary,
            median(salary) over (partition by department)
          from employees
          order by department""")


Exceptions
----------

Exceptions follow the `DB-API 2.0 <https://peps.python.org/pep-0249/>`_
exception hierarchy.

.. class:: SqliteError

   Exception that is the base class of all other error exceptions. You can use
   this to catch all errors with one single except statement.

   .. attribute:: sqlite_errorcode

      Extended result code, e.g. ``2067`` for ``SQLITE_CONSTRAINT_UNIQUE``.
      Only set on errors reported by SQLite.

.. class:: InterfaceError

   Exception raised for errors that are related to the database interface
   rather than the database itself.

.. class:: DatabaseError

   Exception raised for errors that are related to the database. The following
   exception classes are all derived from :class:`DatabaseError`.

.. class:: DataError

   Exception raised for errors that are due to problems with the processed data
   like division by zero, numeric value out of range, etc.

   Corresponds to ``SQLITE_RANGE``, ``SQLITE_MISMATCH`` and ``SQLITE_TOOBIG``
   errors.

.. class:: OperationalError

   Exception raised for errors that are related to the database's operation.
   Raised in most cases for errors when working with the database.

   **Corresponds to most SQLite error codes.**

.. class:: IntegrityError

   Exception raised when the relational integrity of the database is affected,
   e.g. a foreign key check fails or a unique constraint fails.

   Corresponds to ``SQLITE_CONSTRAINT`` errors.

.. class:: InternalError

   Exception raised when the database encounters an internal error.

   Corresponds to ``SQLITE_INTERNAL`` errors.

.. class:: ProgrammingError

   Exception raised for programming errors.

.. class:: NotSupportedError

   Exception raised in case a method or database API was used which is not
   supported by the database.

IntegrityError Subclasses
^^^^^^^^^^^^^^^^^^^^^^^^^

.. class:: UniqueIntegrityError
           NotNullIntegrityError
           ForeignKeyIntegrityError
           CheckIntegrityError
           PrimaryKeyIntegrityError

OperationalError Subclasses
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. class:: DiskFullError
           ReadOnlyError
           DatabaseLockedError
           AuthorizationError

DatabaseError Subclasses
^^^^^^^^^^^^^^^^^^^^^^^^

.. class:: DatabaseCorruptError


Constants
---------

.. attribute:: SQLITE_OK
    :type: int
    :value: 0

    General success response code used by SQLite.

Error codes
^^^^^^^^^^^

.. data:: SQLITE_ERROR
          SQLITE_INTERNAL
          SQLITE_PERM
          SQLITE_ABORT
          SQLITE_BUSY
          SQLITE_LOCKED
          SQLITE_NOMEM
          SQLITE_READONLY
          SQLITE_INTERRUPT
          SQLITE_IOERR
          SQLITE_CORRUPT
          SQLITE_NOTFOUND
          SQLITE_FULL
          SQLITE_CANTOPEN
          SQLITE_PROTOCOL
          SQLITE_EMPTY
          SQLITE_SCHEMA
          SQLITE_TOOBIG
          SQLITE_CONSTRAINT
          SQLITE_MISMATCH
          SQLITE_MISUSE
          SQLITE_NOLFS
          SQLITE_AUTH
          SQLITE_FORMAT
          SQLITE_RANGE
          SQLITE_NOTADB

.. _sqlite-status-flags:

Sqlite Status Flags
^^^^^^^^^^^^^^^^^^^

.. seealso::
   :func:`status`
      Read SQLite status, uses ``sqlite3_status`` internally.

.. data:: SQLITE_STATUS_MEMORY_USED
          SQLITE_STATUS_PAGECACHE_USED
          SQLITE_STATUS_PAGECACHE_OVERFLOW
          SQLITE_STATUS_SCRATCH_USED
          SQLITE_STATUS_SCRATCH_OVERFLOW
          SQLITE_STATUS_MALLOC_SIZE
          SQLITE_STATUS_PARSER_STACK
          SQLITE_STATUS_PAGECACHE_SIZE
          SQLITE_STATUS_SCRATCH_SIZE
          SQLITE_STATUS_MALLOC_COUNT

.. seealso::
   :meth:`Connection.status`
      Read SQLite database status, uses ``sqlite3_db_status`` internally.

.. data:: SQLITE_DBSTATUS_LOOKASIDE_USED
          SQLITE_DBSTATUS_CACHE_USED
          SQLITE_DBSTATUS_SCHEMA_USED
          SQLITE_DBSTATUS_STMT_USED
          SQLITE_DBSTATUS_LOOKASIDE_HIT
          SQLITE_DBSTATUS_LOOKASIDE_MISS_SIZE
          SQLITE_DBSTATUS_LOOKASIDE_MISS_FULL
          SQLITE_DBSTATUS_CACHE_HIT
          SQLITE_DBSTATUS_CACHE_MISS
          SQLITE_DBSTATUS_CACHE_WRITE
          SQLITE_DBSTATUS_DEFERRED_FKS

.. _sqlite-connection-flags:

Sqlite Connection Flags
^^^^^^^^^^^^^^^^^^^^^^^

.. seealso::
   :class:`Connection` and :func:`connect`
      Flags for controlling how connection is opened.

.. data:: SQLITE_OPEN_READONLY
          SQLITE_OPEN_READWRITE
          SQLITE_OPEN_CREATE
          SQLITE_OPEN_URI
          SQLITE_OPEN_MEMORY
          SQLITE_OPEN_NOMUTEX
          SQLITE_OPEN_FULLMUTEX
          SQLITE_OPEN_SHAREDCACHE
          SQLITE_OPEN_PRIVATECACHE

VFS-only Connection Flags
^^^^^^^^^^^^^^^^^^^^^^^^^

Support for these flags is dependent on the VFS providing an implementation.

.. data:: SQLITE_OPEN_DELETEONCLOSE
          SQLITE_OPEN_EXCLUSIVE
          SQLITE_OPEN_AUTOPROXY
          SQLITE_OPEN_WAL
          SQLITE_OPEN_MAIN_DB
          SQLITE_OPEN_TEMP_DB
          SQLITE_OPEN_TRANSIENT_DB
          SQLITE_OPEN_MAIN_JOURNAL
          SQLITE_OPEN_TEMP_JOURNAL
          SQLITE_OPEN_SUBJOURNAL
          SQLITE_OPEN_MASTER_JOURNAL

.. _authorizer-flags:

Authorizer Constants
^^^^^^^^^^^^^^^^^^^^

.. seealso::
   Setting an authorizer callback.
      :meth:`Connection.authorizer`

Return values (along with :data:`SQLITE_OK`) for authorizer callback.

.. data:: SQLITE_DENY
          SQLITE_IGNORE

Operations reported to authorizer callback.

.. data:: SQLITE_CREATE_INDEX
          SQLITE_CREATE_TABLE
          SQLITE_CREATE_TEMP_INDEX
          SQLITE_CREATE_TEMP_TABLE
          SQLITE_CREATE_TEMP_TRIGGER
          SQLITE_CREATE_TEMP_VIEW
          SQLITE_CREATE_TRIGGER
          SQLITE_CREATE_VIEW
          SQLITE_DELETE
          SQLITE_DROP_INDEX
          SQLITE_DROP_TABLE
          SQLITE_DROP_TEMP_INDEX
          SQLITE_DROP_TEMP_TABLE
          SQLITE_DROP_TEMP_TRIGGER
          SQLITE_DROP_TEMP_VIEW
          SQLITE_DROP_TRIGGER
          SQLITE_DROP_VIEW
          SQLITE_INSERT
          SQLITE_PRAGMA
          SQLITE_READ
          SQLITE_SELECT
          SQLITE_TRANSACTION
          SQLITE_UPDATE
          SQLITE_ATTACH
          SQLITE_DETACH
          SQLITE_ALTER_TABLE
          SQLITE_REINDEX
          SQLITE_ANALYZE
          SQLITE_CREATE_VTABLE
          SQLITE_DROP_VTABLE
          SQLITE_FUNCTION
          SQLITE_SAVEPOINT
          SQLITE_COPY
          SQLITE_RECURSIVE

.. _trace-flags:

Trace Constants
^^^^^^^^^^^^^^^

.. seealso::
   Setting a trace callback.
      :meth:`Connection.trace`

.. data:: SQLITE_TRACE_STMT
          SQLITE_TRACE_PROFILE
          SQLITE_TRACE_ROW
          SQLITE_TRACE_CLOSE

.. _limit-constants:

Limit Constants
^^^^^^^^^^^^^^^

.. seealso::
   Setting and getting limits.
      :meth:`Connection.setlimit` :meth:`Connection.getlimit`

.. data:: SQLITE_LIMIT_LENGTH
          SQLITE_LIMIT_SQL_LENGTH
          SQLITE_LIMIT_COLUMN
          SQLITE_LIMIT_EXPR_DEPTH
          SQLITE_LIMIT_COMPOUND_SELECT
          SQLITE_LIMIT_VDBE_OP
          SQLITE_LIMIT_FUNCTION_ARG
          SQLITE_LIMIT_ATTACHED
          SQLITE_LIMIT_LIKE_PATTERN_LENGTH
          SQLITE_LIMIT_VARIABLE_NUMBER
          SQLITE_LIMIT_TRIGGER_DEPTH
          SQLITE_LIMIT_WORKER_THREADS
