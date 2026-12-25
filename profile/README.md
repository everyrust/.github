<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/everyrust/everyrust/main/docs/images/everyrust-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/everyrust/everyrust/main/docs/images/everyrust-logo.svg" height="96" alt="Everyrust">
  </picture>
</p>

<h3 align="center">Rust for every screen.</h3>

<p align="center">
  <img src="https://raw.githubusercontent.com/everyrust/.github/main/profile/greeting.svg" width="100%" alt="A crab sits on Rust code for a greeting. The same app appears with SwiftUI on iOS, Jetpack Compose on Android and HTML on the web. A name is typed, and Hello, world! becomes Hello, Tashi! on all three.">
</p>

Everyrust is a framework for building iOS, Android and web apps in Rust. You write the
logic and the UI once, and each platform draws it with its own native components.

| Platform | Drawn with      |
| -------- | --------------- |
| iOS      | SwiftUI         |
| Android  | Jetpack Compose |
| Web      | HTML            |

> [!NOTE]
> Everyrust is at an early stage, and the UI layer is a prototype. Nothing is published
> to crates.io yet.

## A whole app

This is all the code of the app above.

```rust
use everyrust_core::{App, Command, render::render};
use everyrust_ui::{ImageSource, prelude::*};

everyrust_ui::export_app!(Greeting);

// A picture in the folder `src`.
const CRAB: ImageSource = ImageSource::Embedded(include_bytes!("crab.png"));

#[derive(Default)]
pub struct Greeting;

#[derive(Clone, Debug)]
pub enum Event {
    NameChanged(String),
}

impl App for Greeting {
    type Event = Event;
    type Model = String;
    type ViewModel = Node<Event>;
    type Effect = UiEffect;

    fn update(&self, event: Event, name: &mut String) -> Command<UiEffect, Event> {
        match event {
            Event::NameChanged(new) => *name = new,
        }
        render()
    }

    fn view(&self, name: &String) -> Node<Event> {
        let content = Column::new()
            .child(Image::new(CRAB, "A crab"))
            .child(TextField::new("Your name", name, Event::NameChanged));
        Screen::new(greeting(name), content).into()
    }
}

fn greeting(name: &str) -> String {
    let who = if name.is_empty() { "world" } else { name };
    format!("Hello, {who}!")
}
```

## Try it

```sh
curl -fsSL https://raw.githubusercontent.com/everyrust/everyrust/main/install.sh | sh
everyrust new my-app
```

This works on macOS and Linux, and apps need [Rust](https://rustup.rs). The README in
`my-app` says how to run the app on each platform.

## Learn more

- [everyrust](https://github.com/everyrust/everyrust): the framework, and where to start
- [UI guide](https://github.com/everyrust/everyrust/tree/main/everyrust_ui#readme): widgets, layout, themes, HTTP and storage, and the current limits
- [Examples](https://github.com/everyrust/everyrust/tree/main/examples)
- [Contributing](https://github.com/everyrust/everyrust/blob/main/CONTRIBUTING.md)

---

Everyrust is a fork of [Crux](https://github.com/redbadger/crux) by
[Red Badger](https://red-badger.com/) and the Crux contributors. It is an independent
project, and is not affiliated with or endorsed by Red Badger.
