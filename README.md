# TUI Over SSH
I got inspired to look into the idea of serving TUI applications over SSH after seeing `terminal.shop` so
thought I would have a go at creating my own with Rust, for fun.


## How
Initially I thought about just using OpenSSH with a ForceCommand but I want to avoid having a whitelist of users
or forcing users to connect with a key. I see that `terminal.shop` uses a BubbleTea (Go) TUI and https://github.com/charmbracelet/wish
as the ssh server. Since I'm trying to be a RustLord™️I'm using the [russh crate](https://crates.io/crates/russh) which conveniently
has a [TUI example already](https://github.com/Eugeny/russh/blob/main/russh/examples/ratatui_app.rs). 
It uses [Ratatui](https://ratatui.rs) which seems nice. The example is my starting point.

## Feature Wishlist
* Anyone can browse / have temp access with no persistence.
* Users can sign in automatically by authenticating with an ssh key (i.e connecting with ssh -i ..)
* Option to associate additional keys with the account
* Some kind of 'hello world' terminal app where persistence would be nice (note, todo, something)
* SQLLite db
* limit X sessions per IP
* limit X accounts per IP
* After the platform works, find some more interesting TUI app. A timer?

---
No AI code generation used - Personal Educational/Recreational project
MIT Licence
