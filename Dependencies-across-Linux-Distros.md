| |Arch|Fedora|openSUSE|
|-|-|-|-|
|luajit 2.1.ROLLING|Offical package [luajit](https://archlinux.org/packages/extra/x86_64/luajit/): Lua5.2 compat not open.<br>AUR have [luajit-2.1-lua52-git](https://aur.archlinux.org/packages/luajit-2.1-lua52-git) but outdated|Yes, [luajit-devel](https://packages.fedoraproject.org/pkgs/luajit/luajit-devel/)|TODO|
|wxWidgets 3.2|Yes, [wxwidgets-gtk3](https://archlinux.org/packages/extra/x86_64/wxwidgets-gtk3/)|Yes, [wxGTK-devel](https://packages.fedoraproject.org/pkgs/wxGTK/wxGTK-devel/)|TODO|
|AviSynth+|Yes, [avisynthplus](https://archlinux.org/packages/extra/x86_64/avisynthplus/)|No|TODO|
|FFmpeg 6.1|Yes|Yes, [ffmpeg-free-devel](https://packages.fedoraproject.org/pkgs/ffmpeg/ffmpeg-free-devel/)|TODO|
|ffms2 5.0|[ffms2](https://archlinux.org/packages/extra/x86_64/ffms2/), outdated|No|TODO|

| |Debian|
|-|-|
|luajit 2.1.ROLLING|Offical package [luajit](https://packages.debian.org/bookworm/luajit): Lua5.2 compat not open.|
|wxWidgets 3.2|Yes, libwxbase3.2-1 libwxgtk-gl3.2-1 libwxgtk3.2-1 libwxgtk3.2-dev wx-common wx3.2-headers wx3.2-i18n<br>But on Ubuntu 22.04: use [packages](https://docs.codelite.org/wxWidgets/repo32/) from CodeLite|
|AviSynth+|No|
|FFmpeg 6.1|Yes but likely outdated<br>libavcodec-dev libavdevice-dev libavfilter-dev libavformat-dev libavutil-dev libpostproc-dev libswresample-dev libswscale-dev |
|ffms2 5.0|[libffms2-5](https://packages.debian.org/bookworm/libffms2-5), outdated|