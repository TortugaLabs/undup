# undup Coding Style Guide

This document describes the coding style used by the **undup** code base.
It was written by examining the existing sources, so every rule below
reflects how the code is actually written.  Where the existing code is
inconsistent, the rule describes the dominant convention; when you edit
older code, **match the surrounding code** rather than reformatting it.

## 1. Language and toolchain

* C99, GNU dialect (`-std=gnu99`), minimum compiler gcc 4.8.
* The build must be warning-clean; the Makefile enforces:

  ```make
  PEDANTIC = -Wall -Wextra -Werror -std=gnu99 -pedantic
  ```

* Two build flavours (see the Makefile):
  * `make debug` — development: `-g -D_DEBUG -Og`
  * `make prod` — release: `-O3`, stripped (`LDFLAGS=-s`)
* Code must compile with both glibc and musl (Alpine), and cross-compile
  for ARM via `XBUILD` (`-D_FILE_OFFSET_BITS=64`).

## 2. Files and layout

* One module per file pair: `name.c` plus `name.h`
  (e.g. `inodetab.c`/`inodetab.h`, `hcache.c`/`hcache.h`).
* File names are lower-case with underscores, never CamelCase.
* Test suites live in `name-t.c` (see [Testing](#20-testing)).
* Every source, header, Makefile and script starts with the project
  license header — a `/* ... */` block with four-space indented lines:

  ```c
  /*
   *    This file is part of undup
   *    Copyright (C) 2015, Alejandro Liu
   *
   *    undup is free software; you can redistribute it and/or modify
   *    it under the terms of the GNU General Public License as published by
   *    the Free Software Foundation; either version 2 of the License, or
   *    (at your option) any later version.
   *
   *    undup is distributed in the hope that it will be useful,
   *    but WITHOUT ANY WARRANTY; without even the implied warranty of
   *    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   *    GNU General Public License for more details.
   *
   *    You should have received a copy of the GNU General Public License along
   *    with this program; if not, see <http://www.gnu.org/licenses>
   */
  ```

  Use the year the file was created (2015 for the original files, 2018 for
  `exclude.*`).  Update the year only if the file is substantially changed.
* Generated files (`version.h`, `cu-t.h`) carry no license header.
* Third-party files keep their own license headers and style and are
  **not** reformatted (e.g. `human_readable.c` is borrowed from busybox;
  `lib/` holds submodules).

## 3. Header guards and header contents

* Guard names are the file name in upper case, prefixed with `_` and
  suffixed with `_H`, with `#ifndef`/`#define`/`#endif` at column 0:

  ```c
  #ifndef _UNDUP_H
  #define _UNDUP_H
  ...
  #endif
  ```

* Headers include only what their own declarations need (`stdio.h`,
  `sys/types.h`, `sys/stat.h`, ...).
* Implementation details are hidden behind forward declarations:

  ```c
  struct hcache;
  struct hcache *hcache_new(const char *base,int type,int len);
  ```

  The full `struct hcache { ... };` definition lives in the `.c` file.
* Export only what other modules need.  Everything else is `static` in
  the `.c` file.
* Debug-only helpers are declared under `#ifdef _DEBUG` and stubbed out
  otherwise:

  ```c
  #ifdef _DEBUG
  void duptab_dump(struct duptab *tab);
  #else
  #define duptab_dump(tab) ((void)0)
  #endif
  ```

## 4. Includes

* A `.c` file includes its own header first, then dependencies:

  ```c
  #include "version.h"
  #include "undup.h"
  #include "dedup.h"
  #include "utils.h"
  #ifdef _DEBUG
  #ifdef __GLIBC__
  #include <mcheck.h>
  #else
  #define mtrace()
  #define muntrace()
  #endif
  #endif
  #include "calchash.h"
  #include <malloc.h>
  #include <stdlib.h>
  #include <string.h>
  #include "fscanner.h"
  #include <unistd.h>
  #include "human_readable.h"
  #include "exclude.h"
  ```

* Project headers use `"..."`, system headers use `<...>`.
* No blank lines between includes; one blank line after the include
  block.
* System headers are roughly alphabetical within their group.
* Platform-conditional includes (`#ifdef __GLIBC__` etc.) are nested
  with the body indented two spaces.
* Two files deliberately `#include` a vendored `.c` file (`calchash.c`
  includes the `crypto-algorithms` sources, `test.c` includes `cu.c`);
  this is intentional and only done for third-party code.

## 5. Indentation, braces and line length

* Indentation is **two spaces** per level.  No tabs in code.
* Braces are Allman/BSD style — opening brace on its own line, aligned
  with the construct; closing brace aligned with it:

  ```c
  static void show_version() {
  #ifdef _DEBUG
    printf("undup v%s (DEBUG)\n",version);
  #else
    printf("undup v%s\n",version);
  #endif
    exit(0);
  }
  ```

* `case` labels are indented at the same level as the `switch`, with the
  statements two spaces deeper:

  ```c
    switch (opt) {
    case 'c':
      if (catfp) fclose(catfp);
      catfp = fopen(optarg,"w");
      if (!catfp) perror(optarg);
      break;
    case 'h':
    case '?':
    default: /* '?' */
      ...
      exit(EXIT_FAILURE);
    }
  ```

* Braces may be omitted only for a single trivial statement
  (`if (!catfp) perror(optarg);`); a multi-line body always gets braces.
* Keep lines within **80 columns** as a soft limit; a few long format
  strings and macro definitions run longer, but new code should stay
  close to 80 (never more than ~100).
* In multi-line macro definitions the continuation is aligned with tab
  characters after the backslashes (see `ckptm` in `utils.h`); the macro
  body itself is indented two spaces.

## 6. Whitespace and operators

* One space around binary operators and after keywords:

  ```c
  if (mtime_a < mtime_b) return -1;
  for (i = 0; i < icnt; i++) {
  ```

* No space between a unary operator and its operand (`*fpt`, `-1`).
* `->`, `.`, `++`, `--`, `[]` and casts bind tightly, with no inner
  spaces: `stdat->st_mode & ~S_IFMT`, `s->inodes[s->cnt++]`.
* In declarations and parameter lists, commas are **not** followed by a
  space (this is the code base's signature quirk):

  ```c
  int undup_main(int argc,char **argv);
  static void do_dedup(struct fs_dat *fs,ino_t *inos,int icnt,struct stat *stp,void *ext);
  ```

  In function **calls**, a space follows each comma:

  ```c
  fprintf(fp, "%lu %s %03o ...\n", ...);
  vpath = mystrcat(fs->root,"/",*(fpt++),NULL);
  ```

  (Both appear in places; the two rules above are the dominant pattern —
  when in doubt, match the surrounding code.)
* Pointer declarators attach the `*` to the variable name, not the type:

  ```c
  char *root, **fpt;
  ```

* `if`, `for`, `while`, `switch` take a space before the parenthesis;
  function calls do not.

## 7. Comments

* `/* ... */` block comments document files, functions and sections,
  placed before what they describe:

  ```c
  /* Sorts inodes so oldest is first */
  static int dedup_cmp(const void *a,const void *b) {
  ```

  ```c
  /*
   * Does the actual de-duplication
   */
  ```

* `//` line comments are used for short notes, rationale, and trailing
  explanations:

  ```c
  // OK files are smaller than BLKSZ*2, therefore we already compared
  // all contents
  ```

* Major sections may be separated with a rule line:

  ```c
  //////////////////////////////////////////////////////////////////////
  ```

* Disabled debug code is left in place, marked `//ckpt()`, `//ckmsg(...)`
  or `//~ ...`, rather than deleted:

  ```c
  //ckpt("%llx\n",(long long unsigned)clusters);
  //~ ckptm("hash=%s, len=%d (%llx)\n",hash,cache->hlen,...);
  ```

* Comments explain *why*, not *what* the code visibly does.

## 8. Naming

| Kind | Convention | Example |
|------|------------|---------|
| Files | `lower_case.c`/`.h`, `name-t.c` for tests | `human_readable.c`, `utils-t.c` |
| Public functions | `module_verb` / `module_noun_verb` | `inodetab_add`, `hcache_validate`, `hash_file` |
| Private functions | leading `_` | `_mymalloc`, `_hcache_genkey`, `_duptab_getiter` |
| Structs | lower case `struct name` | `struct hcache`, `struct fs_dat` |
| Private structs | leading `_` | `struct _dupkey`, `struct _inodedat` |
| Typedef'd types | `_t` suffix | `struct excludes_t`, `enum ftypes_t`, `cat_cb_fn_t` |
| Globals | `g` prefix | `gopts` |
| Constants / bit flags | `UPPER_CASE`, `#define`, bits as `(1<<n)` | `BLKSZ`, `EXCLUDES_FULLPATH` |
| Function-pointer typedefs | `_fn_t` suffix | `cat_cb_fn_t` |
| Members / locals | lower case, no prefix, short | `cnt`, `slots`, `itab`, `dtab` |

* Loop counters are `i`, `j`; counts are `cnt`/`icnt`; a `FILE *` is
  `fp`; a file descriptor is `fd`; a length is `len`/`ln`.
* `true`/`false` (defined in `utils.h` as `1`/`0`, guarded with
  `#ifndef`) are used for flag values; plain `0`/`1` also appear.
* Enum constants use an upper-case prefix (`S_FILE`, `S_DIR`, `S_END`).
* Struct members are not aligned in columns and carry no `m_`/`_` prefix.

## 9. Functions

* Return type on its own line, name at column 0, parameters on the same
  line (wrap only if unavoidable):

  ```c
  char *hash_file(const char *file) {
  ```

* Empty parameter lists are written `()` (not `(void)`):

  ```c
  struct duptab *duptab_new() {
  ```

* `static` for everything that is not part of the module's public API.
* Static helpers are defined before first use; `.c` files avoid forward
  declarations.
* Constructors return the new object; destructors free it **and return
  `NULL`** so callers can write the self-assignment idiom:

  ```c
  void fscanner_close(struct fs_dat *dat) {
    if (dat->itab) dat->itab = inodetab_free(dat->itab);
    ...
  }
  ```

* Convention for status returns: `0`/`false`/`NULL` means "no /
  not found / failure to match", non-zero / pointer means success.
* Callbacks follow the `struct { fn; void *ext; }` pattern with a
  designated-initializer at the call site:

  ```c
  struct dedup_cb dpcb = { .do_dedup = do_dedup, .ext = &stats };
  ```

* `qsort` comparators are `static int *_cmp(const void *,const void *)`
  and cast at the top:

  ```c
  static int dedup_cmp(const void *a,const void *b) {
    ino_t ino_a = *((ino_t *)a);
    ino_t ino_b = *((ino_t *)b);
    ...
  }
  ```

## 10. Declarations and scope

* C99 mixed declarations are allowed: declare at the top of the block,
  or at first use (both styles appear; `for (int i = 0; ...)` is fine in
  new code):

  ```c
  int opt, ex_flags, ln;
  ...
  struct duptab *clusters = dedup_cluster(fs.dtab);
  ```

* Related variables are grouped, comma-separated, pointers before
  scalars where convenient: `char **fpt, *basepath, *vpath;`.
* Scope is kept as tight as practical (variables declared inside the
  block that uses them).

## 11. Error handling and exit codes

Three facilities from `utils.h` handle all fatal errors; they are
`do { ... } while(0)` macros and terminate the program:

```c
#define fatal(errcode,...)	do {		\
  trace(__FILE__,__LINE__);			\
  fprintf(stderr,__VA_ARGS__);			\
  putc('\n',stderr);				\
  exit(errcode);				\
  }while(0)
#define errormsg(...)	do {			\
  trace(__FILE__,__LINE__);			\
  fprintf(stderr,__VA_ARGS__);			\
  fputs(": ",stderr);				\
  perror(NULL);					\
  exit(errno);					\
  }while(0)
```

* `fatal(errcode, fmt, ...)` — exit with an explicit code, after
  printing the message and a newline.  Used with `ENOENT`, `EINVAL`,
  `ENODATA`, `ENOMEM`, `EXIT_FAILURE`:

  ```c
  if (fpt == NULL || *fpt==NULL) fatal(ENOENT,"Missing i-node %llx",(long long)inos[0]);
  ```

* `errormsg(fmt, ...)` — report a system-call failure (`perror`) and
  exit with `errno`:

  ```c
  if (lstat(vpath,&stb) == -1) errormsg("lstat(%s)",vpath);
  ```

* `errorexit()` — bare `perror(__func__)` plus `exit(errno)`, wired to
  the uthash `oom()` hook.
* Error messages name the failing call and its arguments
  (`"lstat(%s)"`, `"unlink(%s)"`, `"link(%s->%s)"`).
* A hard usage error prints a `FATAL: ...` line to stderr and exits
  `EXIT_FAILURE`.

## 12. Memory management

* All allocation goes through checked wrappers from `utils.h`:

  * `mymalloc(sz)` — malloc or abort.
  * `mystrdup(str)` — strdup or abort.
  * `mystrcat(...)` — NULL-terminated variadic string concatenation;
    the macro injects `__FILE__`,`__LINE__` and a trailing `NULL`:

    ```c
    #define mystrcat(...) _mystrcat(__FILE__,__LINE__, __VA_ARGS__,NULL)
    basepath = mystrcat(fs->root,"/",*fpt,NULL);
    ```

  On failure they trace the source location, `perror(__func__)` and
  `exit(ENOMEM)`.
* In `_DEBUG` builds the wrappers expand to plain `malloc`/`strdup` so
  that `mtrace()`/valgrind can track the allocations; in release builds
  they map to the checking `_mymalloc`/`_mystrdup`.  (This inversion is
  intentional — do not "fix" it.)
* Every allocation is paired with a matching `free` on all paths; leaks
  are treated as test failures (mtrace + `mallinfo` checks).

## 13. Output and logging

* Progress, status and statistics go to **stderr**:

  ```c
  #define vmsg(...) if (gopts.verbose) fprintf(stderr,__VA_ARGS__)
  ```

  ```c
  vmsg("Using hash: %s\n", hash_name());
  vmsg("Files de-duped: %d\n", stats.files);
  ```

* Verbosity is a counter (`gopts.verbose`): `-q` sets 0, default is 1,
  each `-v` increments.  Detail levels:

  ```c
  if (gopts.verbose > 1) {
    printf("- (%llx):u=%d g=%d m=%03o (%s):%s\n", ...);
  }
  ```

* Machine-readable data (the `-c` catalogue, test output) goes to
  stdout; the help/usage text goes to stderr.

## 14. Debugging facilities

* `_DEBUG` builds (the default for `make debug`) enable:

  * `mtrace()`/`muntrace()` (glibc; stubbed out as no-ops on musl).
  * `ckpt()` / `ckptm(...)` — print a file:line:function checkpoint to
    stderr:

    ```c
    ckpt();
    ckptm("%s (%d:%lu,%d)\n",dat,keylen,sizeof(struct _dupkey),cnt);
    ```

  * `trace(file,line)` — prints `"file",line: `, used by `fatal` etc.
  * `*_dump()` functions for the data structures (only compiled in
    `_DEBUG`, see [Header guards](#3-header-guards-and-header-contents)).
  * `mymalloc`/`mystrdup` degrade to plain malloc/strdup so leaks show
    up in mtrace.

* In release builds all of these expand to `((void)0)`.
* Keep debug-only code under `#ifdef _DEBUG` or as `//ckpt()`-style
  comments; never leave unconditional debug prints.

## 15. Macros

* Multi-statement, statement-like macros are wrapped in
  `do { ... } while(0)` (see `ckpt`, `fatal`, `errormsg`, `lockfile`,
  `trimslashes`, `printhex` in `utils.h`).
* Function-like macro names are lower case when they behave like
  functions (`vmsg`, `hash_type()`, `mystrcat`); constants are
  `UPPER_CASE` (`BLKSZ`, `CH_MD5`).
* Macros that must know the call site inject `__FILE__,__LINE__` into
  an implementation function (`mymalloc` → `_mymalloc`, `mystrcat` →
  `_mystrcat`).
* Parameter-less accessors may be function-like macros
  (`hash_len()`, `hash_name()`) or plain values.
* A variadic helper macro exists for printing hex dumps:
  `printhex(fp,data,max,len)`.

## 16. Portability

* printf-style printing of system types always uses an explicit cast
  matched to the conversion specifier:

  ```c
  (long long)inos[0]                  /* %llx */
  (unsigned long)stdat->st_ino        /* %lu  */
  (unsigned long long)stdat->st_size  /* %llu */
  (int)stdat->st_nlink                /* %d   */
  ```

* glibc-only facilities (`mcheck.h`, `mallinfo`, `malloc_stats`) are
  guarded with `#ifdef __GLIBC__` / `#ifdef __malloc_ptr_t` / `MSTATS`.
* File modes are written as octal literals (`0666`, `0777`) and
  displayed with `%03o`.
* Tests must pass on glibc and musl; do not introduce glibc-only
  assumptions outside the guards.
* Uses C99 but nothing newer (no `//` in pre-C99 contexts that matter;
  gnu99 dialect assumed).

## 17. Command-line handling and help

* Option parsing uses `getopt` with a grouped option string and a
  `switch (opt)`:

  ```c
  while ((opt = getopt(argc,argv,"h?Vqv5SemCPKsc:l:I:X:H:")) != -1) {
  ```

* Help and usage text is maintained **twice**, side by side in
  `undup.c`: once as `fputs(...,stderr)` lines for `-h`, and once as
  `// ...` AsciiDoc comment lines that the `manify` tool turns into
  `undup.1`/`undup.adoc` (`make docs`).  When adding an option, update
  both, plus `README.md`:

  ```c
  fputs("\t-e: execute (disables dry-run mode)\n",stderr);
  // *-e*::
  //    creates hardlinks (disables the default, dry-run mode)
  ```

* The usage line is `Usage: %s [options] dir\n`; `-h`, `-?` and the
  default case all show help and `exit(EXIT_FAILURE)`.

## 18. Module implementation pattern

A typical module (`hcache`, `duptable`, `inodetab`, `excludes`, ...):

* Opaque struct forward-declared in the header, defined in the `.c`.
* `mod_new(...)` / `mod_free(...)` lifecycle; `mod_free` returns `NULL`.
* `mod_add` / `mod_get` / `mod_count` / `mod_del` / `mod_put` accessors.
* Iterators where needed: `mod_first(tab,&cnt,&st)` / `mod_next(...)`.
* Caller-supplied `void *ext` (extension) passed through callbacks.
* Debug `mod_dump` available only in `_DEBUG` builds.
* Data structures come from uthash (`UT_hash_handle hh`, `HASH_*`
  macros) and utarray/utlist; their `oom`/`uthash_fatal` hooks are
  redirected to the project error handlers in `utils.h`.
* Hash algorithm plug-ins register into a vtable struct of function
  pointers (`struct IHash calchash`); the public API is a set of small
  macros (`hash_new()`, `hash_update()`, `hash_free()`).

## 19. Program entry points

* `main()` lives in `main.c` and only dispatches:

  ```c
  int main(int argc,char **argv) {
    if (argc == 0) fatal(EXIT_FAILURE,"Exec error");
    if (strcmp(argv[0],"hconvert") == 0) return hconvert_main(argc,argv);
    ...
    return undup_main(argc,argv);
  }
  ```

* Each sub-command is a `*_main(argc,argv)` function.
* Global state is kept in a single options struct
  (`struct undup_opts gopts;` in `undup.h`).

## 20. Testing

* Unit tests use the **cu** framework and live in `name-t.c` next to
  the module they test.  `make check` builds `test` and runs it, then
  compares the captured output against the files in `regressions/`.
* Test files are registered automatically — `scripts/gentests` scans
  them for `TEST(...)` lines and generates `cu-t.h`.
* Test naming: `module_feature` in snake_case:

  ```c
  TEST(duptable_checked) { ... }
  TEST(hcache_noval) { ... }
  TEST(sha256check) { ... }
  ```

* Assertions: `assertTrue`, `assertFalse`, `assertEquals`,
  `assertNotEquals`.  Guard cleanup when a pre-condition may fail:

  ```c
  base = mkdtemp(tpl);
  assertTrue(base);
  if (base == NULL) return;
  ```

* `forktest(xcode)` runs the remainder of a test in a child process and
  asserts that the child exits with status `xcode` (for crash/exit
  tests).  Temporary files come from `mkstemp`/`mkdtemp` with `XXXXXX`
  templates; fixtures are built with `mkfile`, `mklink`, `populate` and
  removed with `rm_rf` (see `test.h`).
* Tests print to stdout; the expected output is checked in under
  `regressions/<suite>.out` (`.err` for stderr).  After changing test
  output, regenerate the regression files deliberately.
* Test runs are seeded; when the seed is not set via `CU_SEED`, the
  program prints `repeat run with CU_SEED=<n>` so failures can be
  reproduced.

## 21. Build system and CI

* GNU make only.  Targets: `debug`, `prod`, `check`, `docs`, `clean`,
  `realclean`, `help`.
* Dependencies are generated with `-MM` into `.d` files and pulled in
  with `-include $(OBJS:.o=.d)`.
* `version.h` is regenerated from `git describe --dirty=_Exp` by the
  `vcheck` target; it contains `const char version[] = "...";`.
* Third-party libraries live under `lib/` as git submodules (uthash,
  cu, crypto-algorithms) or tarballs (gdbm).  Never patch them in
  place; carry patches under `lib/` (`cu-patch`).
* Build options: `EMBED_GDBM=1` and `LXFLAGS=-static` for a static
  binary; `XBUILD` is the reference ARM cross-compile wrapper.
* CI (`github/workflows/cicd.yaml`) must pass for three variants:
  system gdbm, embedded gdbm, and static.
* Formatting is not machine-enforced; keep the checklist below in mind
  when reviewing.

## 22. Quick checklist

* [ ] GPL header with correct year on every new file
* [ ] 2-space indent, Allman braces, `case` at `switch` level
* [ ] `_MODULE_H` include guard; opaque struct; `static` internals
* [ ] lower_case names, `module_verb` functions, `_private` helpers
* [ ] no space after commas in declarations; space after commas in calls
* [ ] `mymalloc`/`mystrdup`/`mystrcat` for allocation, paired `free`
* [ ] `fatal()`/`errormsg()`/`errorexit()` for error paths
* [ ] progress via `vmsg` to stderr; stdout for data only
* [ ] printf casts for `%llx`/`%llu`/`%ld` system types
* [ ] debug prints as `ckpt()`/`ckptm()` or `//ckpt()` comments
* [ ] new module ⇒ `name.c`/`name.h` + `name-t.c` with `TEST()`s
* [ ] `-Wall -Wextra -Werror -pedantic` clean; glibc **and** musl
* [ ] when touching old code, match the surrounding style
