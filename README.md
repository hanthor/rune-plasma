# rune-plasma

KDE Plasma for Rune: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

Breeze's colours and icons, Kirigami's pages, messages and dialogs, and the form cards of Kirigami
Addons. The widgets have their icons without Breeze installed.

## An app

```rust
use rune_plasma::{App, Application, Build, Button, rune::El, window};

struct Hello(u32);

impl App for Hello {
    fn view(&self, b: &mut Build<'_, Self>) -> El {
        let button = Button::new("more", format!("&Pressed {} times", self.0))
            .on_press(|app: &mut Self, _| app.0 += 1)
            .build(b);
        window(b).center().child(button)
    }
}

Application::new("org.example.Hello", "Hello").run(|_| Hello(0));
```

`cargo run --example plasma-gallery` shows the widgets.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | this one |
| COSMIC | [rune-libcosmic](https://github.com/hanthor/rune-libcosmic) |
| Niri | [rune-dux](https://github.com/hanthor/rune-dux) |
| Xfce | [rune-xfce](https://github.com/hanthor/rune-xfce) |
| Pantheon | [rune-pantheon](https://github.com/hanthor/rune-pantheon) |
| Shared by all | [rune-desktop](https://github.com/hanthor/rune-desktop) |

This was `crates/rune-plasma` in rune-adwaita, and its history came along.
