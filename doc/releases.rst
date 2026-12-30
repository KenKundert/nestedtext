.. _implementation changes:

********
Releases
********

.. currentmodule:: nestedtext

This page documents the changes in the Python implementation of *NestedText*.
Changes to the *NestedText* language are shown in :ref:`language changes`.


Latest development version
--------------------------

| Version: 3.9b1
| Released: 2026-09-18


v3.9 (2026-??-??)
-----------------

- Added :class:`NestedTextDataError` exception, which is intended to be used to 
  report errors in data derived from a *NestedText* document.
- Comment and spacing support has been added to keymaps.  Comments are now 
  captured by the loader and placed in the keymap, and will be re-emitted by the 
  dumper if supplied with the same keymap.  In between, the comments and spacing 
  can be adjusted or new comments added.  Comments are associated with adjacent 
  data items, and so travel with those items if the data is reorganized.
  See :doc:`comments` for the full placement rules.
- Inline dump form (``[ ]``/``{ }``) is suppressed when any data item in the
  collection has comments attached via the keymap, so comments are never
  silently dropped by the inliner.
- Added the :class:`Comment` class, which is used to hold comments in keymaps.
- Added a *spacing* argument to :func:`dumps` / :func:`dump` that controls
  vertical layout in the rendered output.  The spacing is specified based on the 
  nesting level of the data, and can be overridden by spacing rules specified in 
  a keymap.
- Added :func:`annotate()`, a function that is used to build or modify
  the keymaps passed to a dumper in order to add comments and spacing rules.
- The *map_keys* argument of :func:`dump` and :func:`dumps` has been replaced
  by two arguments: *keymap* (a keymap dict, for original-key recovery and
  comment re-emission) and *format_key* (a callable, for key presentation
  transforms such as reformatting or colorizing).  When both are given, *keymap*
  is applied first and *format_key* receives the recovered original key.
- Removed *get_value_from_keys()*, *get_lines_from_keys()*,
  *get_original_keys()*, and *join_keys()*.
- Adds *inline_count* argument to :func:`dump` and :func:`dumps`.
- Fixed ignoring duplicate keys with the *on_dup* argument when the duplicate has
  a multiline value, or when an *on_dup* function ignores more than one key.
- Fixed dumping values that are converted to a dictionary or list when their key
  must be given in multiline form.  They were output as a string.
- Fixed the keys of the values in nested inline dictionaries in keymaps, and as
  passed to *normalize_key* and *on_dup*.  They did not include all parents.
- Fixed loading files that are opened in binary mode and contain a byte order
  mark or Windows line endings.

.. warning::

    The *map_keys* argument to :func:`dump` and :func:`dumps` has been replaced 
    by two arguments: *keymap* and *format_key*.  Previously *maps_keys* could 
    be a keymap or a function, but you could only choose one.  By separating it 
    into two arguments, you can now specify both.  Generally *keymap* does the 
    heavy lifting of restoring keys to their original form and inserting 
    comments.  Then *format_keys* can be used to tweak the keys if desired 
    before outputting the *NestedText* document.


v3.8 (2025-12-26)
-----------------

**Bug Fixes**:

- Catch multiline key not followed by indented value.
- Make line-ending recognition consistent for files and strings.
- Fix bug in :func:`get_value()`.
- Report error if there is content that follows top-level inline dictionary.

**Enhancements**:

- Support files that have utf8 byte-order marker (BOM).
- Allow binary files to be passed to :func:`load()` and :func:`dump()`.
- Allow byte strings to be passed to :func:`loads()`.

**Tests**:

In version 3.8 a new implementation independent suite of tests has replaced the 
original suite.  These tests should be more comprehensive and more independent 
of the Python implementation of *NestedText*.


v3.7 (2024-04-27)
-----------------
- Added ability to disable support for inlines using *dialect* argument to 
  :func:`load()` and :func:`loads()`.
- Added :func:`get_keys()`, :func:`get_value()`, :func:`get_line_numbers()`, and 
  :func:`get_location()`.
- Deprecated *get_value_from_keys()*, *get_lines_from_keys()*,
  *get_original_keys()*, and *join_keys()*.
- Added *offset* argument to :meth:`Location.as_line()`.
- Add ability to specify *source* to :func:`load()`.
- Clarified policy on white space in inline strings.


v3.6 (2023-05-30)
-----------------

- De-duplicating with the *on_dup* argument to :func:`loads` now works well for 
  error reporting with keymaps.
- The *map_keys* argument has been added to :func:`dump` and :func:`dumps`.
  In v3.9 this was split into two arguments: *keymap* (dict only, for comment
  and original-key recovery) and *format_key* (callable only, for key
  presentation transforms).  *map_keys* has been removed.

.. warning::

    The *sort_keys* argument to :func:`dump` and :func:`dumps` has changed.  
    When passing a call-back function to *sort_keys*, that call-back function 
    now has a second argument, *parent_keys*.  In addition, the first argument 
    has changed.  It is now a tuple with three members rather than two, with the 
    new and leading member being the mapped key rather than the original key.

.. warning::

    The state passed to the *on_dup* functions of :func:`dump` and :func:`dumps` 
    no longer contains the value associated with the duplicate key.


v3.5 (2022-11-04)
-----------------

- Minor refinements and fixes.


v3.4 (2022-06-15)
-----------------

- Improved the *on_dup* parameter to :meth:`load` and :meth:`loads`.
- Added *strict* argument to :func:`join_keys`.

.. warning::

    Be aware that the new version of the *on_dup* parameter is not compatible 
    with previous versions.


v3.3 (2022-06-07)
-----------------

- Add *normalize_key* argument to :meth:`load` and :meth:`loads`.
- Added utility functions for operating on keys and keymaps:

  - *get_value_from_keys*
  - *get_lines_from_keys*
  - *get_original_keys*
  - *join_keys*

- None passed as key is now converted to an empty string rather than "None".


v3.2 (2022-01-17)
-----------------

- Add circular reference detection and reporting.


v3.1 (2021-07-23)
-----------------

- Change error reporting for :func:`dumps` and :func:`dump` functions;
  culprit is now the keys rather than the value.


v3.0 (2021-07-17)
-----------------

- Deprecate trailing commas in inline lists and dictionaries.
- Adds *keymap* argument to :func:`load` and :func:`loads`.
- Adds *inline_level* argument to :func:`dump` and :func:`dumps`.
- Implement *on_dup* argument to :func:`load` and :func:`loads` in inline 
  dictionaries.
- Apply *convert* and *default* arguments of :func:`dump` and :func:`dumps` to 
  dictionary keys.

.. warning::

    Be aware that aspects of this version are not backward compatible.
    Specifically, trailing commas are no longer supported in inline dictionaries 
    and lists.  In addition, ``[ ]`` now represents a list that contains an 
    empty string, whereas previously it represented an empty list.


v2.0 (2021-05-28)
-----------------

- Deprecate quoted keys.
- Add multiline keys to replace quoted keys.
- Add inline lists and dictionaries.
- Move from *renderers* to *converters* in :func:`dump` and :func:`dumps`.  
  Both allow you to support arbitrary data types.  With *renderers* you 
  provide functions that are responsible for directly creating the text to 
  be inserted in the *NestedText* output.  This can be complicated and error 
  prone.  With *converters* you instead convert the object to a known 
  *NestedText* data type (dict, list, string, ...) and the *dump* function 
  automatically formats it appropriately.
- Restructure documentation.

.. warning::

    Be aware that aspects of this version are not backward compatible.

    1. It no longer supports quoted dictionary keys.

    2. The *renderers* argument to :func:`dump` and :func:`dumps` has been replaced by *converters*.

    3. It no longer allows one to specify *level* in :func:`dump` and :func:`dumps`.


v1.3 (2021-01-02)
-----------------

- Move the test cases to a submodule.

.. note::

    When cloning the *NestedText* repository you should use the --recursive 
    flag to get the *official_tests* submodule::

        git clone --recursive https://github.com/KenKundert/nestedtext.git

    When updating an existing repository, you need to initialize the 
    submodule after doing a pull::

       git submodule update --init --remote tests/official_tests

    This only need be done once.


v1.2 (2020-10-31)
-----------------

- Treat CR LF, CR, or LF as a line break.
- Always quote keys that start with a quote.


v1.1 (2020-10-13)
-----------------

- Add ability to specify return type of :func:`load` and :func:`loads`.
- Quoted keys are now less restricted.
- Empty dictionaries and lists are rejected by :func:`dump` and 
  :func:`dumps` except as top-level object if *default* argument is 
  specified as 'strict'.

.. warning::

    Be aware that this version is not fully backward compatible.  Unlike 
    previous versions, this version allows you to restrict the type of the 
    return value of the :func:`load` and :func:`loads` functions, and the 
    default is 'dict'.  The previous behavior is still supported, but you 
    must explicitly specify `top='any'` as an argument.

    This change results in a simpler return value from :func:`load` and 
    :func:`loads` in most cases. This substantially reduces the chance of 
    coding errors.  It was noticed that it was common to simply assume that 
    the top-level was a dictionary when writing code that used these 
    functions, which could result in unexpected errors when users 
    hand-create the input data. Specifying the return value eliminates this 
    type of error.

    There is another small change that is not backward compatible. The 
    source argument to these functions is now a keyword only argument.


v1.0 (2020-10-03)
-----------------
- Production release.


.. ignore earlier releases:

    v0.6 (2020-09-26)
    -----------------
    - Added :func:`load` and :func:`dump`.
    - Eliminated *NestedTextError.get_extended_codicil*.


    v0.5 (2020-09-11)
    -----------------
    - allow user to manage duplicate keys detected by :func:`loads`.


    v0.4 (2020-09-07)
    -----------------
    - Change rest-of-line strings to include all characters given, including 
    leading and trailing quotes and spaces.
    - The *NestedText* top-level is no longer restricted to only dictionaries 
    and lists. The top-level can now also be a single string.
    - :func:`loads` now returns *None* when given an empty *NestedText* document.
    - Change :exc:`NestedTextError` attribute names to make them more consistent 
    with those used by JSON package.
    - Added *NestedTextError.get_extended_codicil*.


    v0.3 (2020-09-03)
    -----------------
    - Allow comments to be indented.


    v0.2 (2020-09-02)
    -----------------
    - Minor enhancements and bug fixes.


    v0.1 (2020-08-30)
    -----------------
    - Initial release.
