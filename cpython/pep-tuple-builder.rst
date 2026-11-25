## Existing APIs

Public APIs:

* ``PyTuple_Pack()``
* ``PyList_AsTuple()``
* ``PySequence_Tuple()``
* ``PyTuple_FromArray()``: added to Python 3.15
* ``Py_BuildValue("(OOO)", item1, item2, item3)``
* ``_PyTuple_Resize()``: documented even if it starts with ``_Py``

Internal APIs:

* ``_PyTuple_FromArraySteal()``
* ``_PyTuple_FromPair()``
* ``_PyTuple_FromPairSteal()``
* ``_PyList_AsTupleAndClear()``
* ``_PyTuple_Recycle()``
* ``_PyTuple_RESET_HASH_CACHE()``
* ``tuple_alloc()``: caller must call _PyObject_GC_TRACK()

## History

### Existing API

* ``PyTuple_New()``
* ``PyTuple_SetItem()``
* ``PyTuple_SET_ITEM()``

``PyTuple_SetItem()`` raises SystemError if the refcount is not 1.

### Rationale on incomplete objects

2023 C API Working Group issues:

* `Disallow creation of incomplete/inconsistent objects
  <https://github.com/capi-workgroup/problems/issues/56>`_
* `Disallow mutating immutable objects
  <https://github.com/capi-workgroup/api-evolution/issues/20>`_
* `Avoid creating incomplete/invalid objects
  <https://github.com/capi-workgroup/api-evolution/issues/36>`_


### 2012

* https://github.com/python/cpython/issues/59313
* Pablo `closed the issue <https://github.com/python/cpython/issues/59313#issuecomment-1093583155>`__ in 2021

### 2023

* Issue: `C API: Add internal C API to build a tuple: _PyTupleBuilder
  <https://github.com/python/cpython/issues/107137>`_
* PR: `Add _PyTupleBuilder API to the internal C API
  <https://github.com/python/cpython/pull/107139>`_

Structure allocated on the stack::

    typedef struct _PyTupleBuilder {
        PyObject* small_tuple[16];
        PyObject *tuple;
        PyObject **items;
        size_t size;
        size_t allocated;
    } _PyTupleBuilder;

Usage::

    _PyTupleBuilder builder;
    if (_PyTupleBuilder_Init(&builder, size) < 0) {
        return NULL;
    }

API::

    int _PyTupleBuilder_Alloc(_PyTupleBuilder *builder, size_t size);
    int _PyTupleBuilder_Init(_PyTupleBuilder *builder, Py_ssize_t size);
    void _PyTupleBuilder_AppendUnsafe(_PyTupleBuilder *builder, PyObject *item);
    int _PyTupleBuilder_Append(_PyTupleBuilder *builder, PyObject *item);
    void _PyTupleBuilder_Dealloc(_PyTupleBuilder *builder);
    PyObject* _PyTupleBuilder_Finish(_PyTupleBuilder *builder);

### 2024 misc

PySequence_Tuple() fix (2024) using _PyList_AsTupleAndClear():

* `GH-127058: Make PySequence_Tuple safer and probably faster.
  <https://github.com/python/cpython/pull/127758>`_

Make _PyTuple_FromArray() function public:

* Issue: `[C API] Make _PyTuple_FromArray() function public
  <https://github.com/python/cpython/issues/111489>`_
* PR: `gh-111489: Add PyTuple_FromArray() function
  <https://github.com/python/cpython/pull/139691>`_

Python 3.15 adds `PyTuple_FromArray()
<https://docs.python.org/dev/c-api/tuple.html#c.PyTuple_FromArray>`_.

### 2025

* Issue: `Add PyTupleWriter API
  <https://github.com/python/cpython/issues/139888>`_
* PR: `Add PyTupleWriter C API
  <https://github.com/python/cpython/pull/139891>`_
* PR: `Add PyTupleWriter C API (stack flavor)
  <https://github.com/python/cpython/pull/140129>`_

Structure allocated on the heap memory, with a free list of 1 item::

    struct PyTupleWriter {
        PyObject* small_tuple[16];
        PyObject *tuple;
        PyObject **items;
        size_t size;
        size_t allocated;
    };

API::

    PyTupleWriter* PyTupleWriter_Create(Py_ssize_t size);
    int PyTupleWriter_Add(
        PyTupleWriter *writer,
        PyObject *item);
    int PyTupleWriter_AddSteal(
        PyTupleWriter *writer,
        PyObject *item);
    int PyTupleWriter_AddArray(
        PyTupleWriter *writer,
        PyObject *const *array,
        Py_ssize_t size);
    PyObject* PyTupleWriter_Finish(PyTupleWriter *writer);
    void PyTupleWriter_Discard(PyTupleWriter *writer);


### 2026

* Issue: `Add PyTupleWriter API
  <https://github.com/python/cpython/issues/161694>`_
* PR: `Add PyTupleWriter API
  <https://github.com/python/cpython/pull/161639>`_
* Implementation:

  * ``PyTupleWriter*`` is just a ``PyTupleObject *``,
    there is no real ``PyTupleWriter`` structure.

API::

    PyTupleWriter* PyTupleWriter_Create(Py_ssize_t size);
    PyObject* PyTupleWriter_Finish(PyTupleWriter *writer);
    PyObject* PyTupleWriter_FinishWithSize(
        PyTupleWriter *writer,
        Py_ssize_t final_size);
    void PyTupleWriter_Discard(PyTupleWriter *writer);
    Py_ssize_t PyTupleWriter_GetSize(PyTupleWriter *writer);
    int PyTupleWriter_SetItem(
        PyTupleWriter *writer,
        Py_ssize_t index,
        PyObject *item);
    int PyTupleWriter_SetItems(
        PyTupleWriter *writer,
        Py_ssize_t index,
        PyObject *const *items,
        Py_ssize_t nitem);
    int PyTupleWriter_Resize(
        PyTupleWriter **writer,
        Py_ssize_t new_size);

## Other notes

### HPy tuple builder API

HPy API has `HPyTupleBuilder API
<https://docs.hpyproject.org/en/stable/api-reference/builder.html>`__::

    HPyTupleBuilder HPyTupleBuilder_New(HPyContext *ctx, HPy_ssize_t size);
    void HPyTupleBuilder_Set(HPyContext *ctx, HPyTupleBuilder builder,
                             HPy_ssize_t index, HPy h_item);
    HPy HPyTupleBuilder_Build(HPyContext *ctx, HPyTupleBuilder builder);
    void HPyTupleBuilder_Cancel(HPyContext *ctx, HPyTupleBuilder builder);

### Initialize tuple with None

* PR: `Do not allow incomplete tuples, or tuples with NULLs
  <https://github.com/python/cpython/pull/117747>`_

### Add _PyTuple_NewNoTrack() internal API

* PR: `Add _PyTuple_NewNoTrack() internal C API
  <https://github.com/python/cpython/pull/107183>`__

### Convert a list to a tuple

Python 3.16 adds `PyDict_AsFrozenDictAndClear
<https://docs.python.org/dev/c-api/dict.html#c.PyDict_AsFrozenDictAndClear>`_.

* 2023: https://github.com/python/cpython/issues/107137#issuecomment-1689718305 benchmark
* 2026: PR: `Add PyList_AsTupleAndClear() function
  <https://github.com/python/cpython/issues/161635>`_

## Performance

XXX
