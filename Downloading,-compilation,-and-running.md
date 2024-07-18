### Dependencies
on Debian-based distros, run `sudo apt install libao-dev libsamplerate0-dev` <br>
on Arch-based distros, run `sudo pacman -S libao libsamplerate` <br>
on Fedora, run `sudo dnf install libao-devel libsamplerate-devel` <br>

### Downloading

You can download MicroRDS directly on its [website](https://barteqcz.github.io/MicroRDS/) or using `git`:

```
git clone https://github.com/barteqcz/MicroRDS
```

### Tweaking the features

If you prefer the program to work in the RBDS mode, refer to the Makefile file for relevant instructions. RBDS is disabled by default.

### Compilation

Go to the `src` folder, and simply run `make`. If you want to enable RBDS, do it before running `make`.

## Running

Once you compiled the program, use `./micrords` to run it. Run `./micrords -h` for help. 