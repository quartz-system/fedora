# quartz on Fedora

The planned installer defaults to KDE Plasma. Choose another desktop during setup to replace Plasma in the initial system. The quartz framework and gem manager come with every choice.

Each desktop supplies a Fedora-compatible session. The installer should offer every compatible desktop in its configured sources and allow an additional source. Check that the chosen session is available before installing. Show any missing requirements and let the user choose again.

Opal should run unchanged. The framework must supply its display, input and desktop session interfaces on Linux. The Fedora image registers the session with the login manager. Offer opal once the same build can manage windows and input on both hosts. Its plane and presets belong in opal settings.

Fedora manages the host and desktop updates. Switching desktops must preserve installed gems and user data. A stock Linux framework installation leaves the existing desktop alone.

This repository records the installer design. It does not yet build an installable image.
