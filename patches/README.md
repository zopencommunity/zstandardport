# Patches

## zos-build.patch

Three build-time changes, none touching the compression code.

**`setup_zstd.py` — accept `compiler_type == "zos"`.** The function branches on
`unix` / `msvc` / `mingw32` and raises otherwise, so the build stops at
`unhandled compiler type: zos` before compiling anything. Everything it does
for a unix compiler applies here unchanged.

**`setup.py` — skip the cffi backend on z/OS.** `make_cffi` preprocesses a
generated header that it writes with `tempfile.mkstemp`. That produces an
untagged file, the compiler reads it as EBCDIC, and it cannot open it at all:

```
fatal error: cannot open file '/tmp/tmpXXXXXXXX.h': EDC5122I Input/output error.
```

The error names an I/O problem, which reads as a full disk or a permissions
fault rather than a file-tagging one. Tagging the temp file would also fix it,
but skipping the backend is smaller and loses nothing: `backend_c` is tried
first on CPython and cffi is the PyPy fallback, so this platform uses the C
extension either way. The check asserts `zstandard.backend == "cext"` so that
stays true.

**`pyproject.toml` — drop cffi from the build requirements.** Skipping the
backend is not enough on its own. pip's build isolation installs everything in
`[build-system] requires` into a fresh environment that cannot see the packages
the interpreter ships, so it tries to *build* cffi from its sdist -- which needs
libffi headers z/OS does not have. The build then fails before any of zstandard
is compiled, and the visible error is whatever cffi's compile produced rather
than anything about zstandard.

None of the three is z/OS-specific in a way upstream would object to; the first
in particular is a one-word change that would help any platform whose compiler
type is not one of the three hardcoded names.
