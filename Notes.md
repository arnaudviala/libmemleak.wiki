# TODO

[ ] have an autostart
    The idea is to have a very basic mode. When we run the program with
    libmemleak monitoring everything from the start. Then, stop the program and show the leaks.

[ ] add support for i.MX platform
    Caveats:
    [ ] need to compile binutils myself for libbfd+bfd.h. Perhaps 2.21 or 2.25 ?
    [ ] need to compile readline as well (for memleak_control)

[ ] implement the correct `stats 0` that disable printing stats

[ ] in idtm, using Ctrl+C is stopping memleak before the end of idtm
    it's because we're in the signalHandler and apparently, we're calling exit() ?!?

[ ] have backtraces regrouped like valgrind's massif
    for example, multiple screen/widget might call a Label::Create() which is leaking.
    Would be good to regroup all this.
    + malloc
      + Label::Create
        + Widget1
        + Widget2
        + Widget3
        + ...
        