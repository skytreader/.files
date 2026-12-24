# Ubuntu 26.04 problems

## Krita-Wacom combo not compatible with the default Wayland version

Downgrade (x)Wayland to version 24.1.9. Then hold:

```
sudo apt-mark hold xwayland
```

## Window tiling is too aggressive

What happens is everytime a window crosses a monitor, it becomes primed to snap
to half the next monitor. There is no obvious way to cancel this and it is super
annoying because I don't tile my windows like that. Solution:

```
gnome-extensions disable tiling-assistant@ubuntu.com
```

This fixes the problem _and_ preserves the behavior where pushing a window to
the top of the screen maximizes it.

**DO NOT TOUCH** to preserve window maximize behavior mentioned. This is only
here for completeness (and is set to the "good" value of `true`).

```
gsettings set org.gnome.mutter edge-tiling true
```
