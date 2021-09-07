Installation
------------------------
### Cargo
*Make sure the ~/.cargo/bin is in your path*
```
cargo install rustcat
```

### Kali/Debian
1. Download latest .deb file from [Here](https://github.com/robiot/rustcat/releases/latest)
2. Run `sudo apt install ./the-deb-file.deb`

### Arch
```
git clone https://aur.archlinux.org/rustcat.git
cd rustcat
makepkg -si
```
Or with yay:
```
yay -S rustcat
```

<br>

### Compile yourself
To compile yourself

Download the source, cd into the dir and run
```
cargo build --release
```
*The executable will be placed in ./target/release/rc*

<br>

*If you want it on windows you need to remove everything related to termion, unix & reverse shell from the source since its not made to work with windows yet :)*