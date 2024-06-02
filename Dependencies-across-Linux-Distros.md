| |Arch|Fedora|
|-|-|-|
|luajit 2.1.ROLLING|Offical package [luajit](https://archlinux.org/packages/extra/x86_64/luajit/): Lua5.2 compat not open.<br>AUR have [luajit-2.1-lua52-git](https://aur.archlinux.org/packages/luajit-2.1-lua52-git) but outdated|Yes, [luajit-devel](https://packages.fedoraproject.org/pkgs/luajit/luajit-devel/)|
|wxWidgets 3.2|Yes, [wxwidgets-gtk3](https://archlinux.org/packages/extra/x86_64/wxwidgets-gtk3/)|Yes, [wxGTK-devel](https://packages.fedoraproject.org/pkgs/wxGTK/wxGTK-devel/)|
|AviSynth+|Yes, [avisynthplus](https://archlinux.org/packages/extra/x86_64/avisynthplus/)|No|
|FFmpeg 6.1|Yes|Yes, [ffmpeg-free-devel](https://packages.fedoraproject.org/pkgs/ffmpeg/ffmpeg-free-devel/)|
|ffms2 5.0|[ffms2](https://archlinux.org/packages/extra/x86_64/ffms2/), outdated|Yes [ffms2-devel](https://fedora.pkgs.org/rawhide/rpmfusion-free-x86_64/ffms2-devel-5.0-1.fc41.x86_64.rpm.html), but in RPM Fusion|

| |openSUSE|
|-|-|
|Boost|Yes, libboost_chrono-devel libboost_headers-devel libboost_filesystem-devel libboost_locale-devel libboost_regex-devel libboost_program_options-devel|
|luajit 2.1.ROLLING|?, [luajit-devel](https://mirrors.tuna.tsinghua.edu.cn/opensuse/tumbleweed/repo/oss/x86_64/luajit-devel-5.1.2.1.0+git.1707061634.0d313b2-1.1.x86_64.rpm)|
|wxWidgets 3.2|Yes [wxGTK3-3_2-devel](https://mirrors.tuna.tsinghua.edu.cn/opensuse/tumbleweed/repo/oss/x86_64/wxGTK3-3_2-devel-3.2.4-3.2.x86_64.rpm)<br>but "wxGTK3-3_2" in leap is actually 3.1|
|AviSynth+|No|No|
|FFmpeg 6.1|Yes but likely outdated<br>ffmpeg-6-libavcodec-devel ffmpeg-6-libavdevice-devel ffmpeg-6-libavfilter-devel ffmpeg-6-libavformat-devel ffmpeg-6-libavutil-devel ffmpeg-6-libpostproc-devel ffmpeg-6-libswresample-devel ffmpeg-6-libswscale-devel|
|ffms2 5.0|[libffms2-devel](https://mirrors.tuna.tsinghua.edu.cn/opensuse/tumbleweed/repo/oss/x86_64/libffms2-devel-2.40+44-1.8.x86_64.rpm), outdated|

| |Debian|
|-|-|
|luajit 2.1.ROLLING|Offical package [luajit](https://packages.debian.org/bookworm/luajit): Lua5.2 compat not open.|
|wxWidgets 3.2|Yes, libwxbase3.2-1 libwxgtk-gl3.2-1 libwxgtk3.2-1 libwxgtk3.2-dev wx-common wx3.2-headers wx3.2-i18n<br>But on Ubuntu 22.04: use [packages](https://docs.codelite.org/wxWidgets/repo32/) from CodeLite|
|AviSynth+|No|
|FFmpeg 6.1|Yes but likely outdated<br>libavcodec-dev libavdevice-dev libavfilter-dev libavformat-dev libavutil-dev libpostproc-dev libswresample-dev libswscale-dev |
|ffms2 5.0|Yes, [libffms2-dev](https://packages.debian.org/bookworm/libffms2-dev)|