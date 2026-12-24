<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/everyrust/everyrust/main/docs/images/everyrust-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/everyrust/everyrust/main/docs/images/everyrust-logo.svg" height="96" alt="Everyrust">
  </picture>
</p>

<h3 align="center">Rust for every screen.</h3>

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

```rust
use everyrust_core::{App, Command, render::render};
use everyrust_ui::prelude::*;

everyrust_ui::export_app!(Counter);

#[derive(Default)]
pub struct Counter;

#[derive(Clone, Debug)]
pub enum Event {
    AddPressed,
}

impl App for Counter {
    type Event = Event;
    type Model = u32;
    type ViewModel = Node<Event>;
    type Effect = UiEffect;

    fn update(&self, event: Event, count: &mut u32) -> Command<UiEffect, Event> {
        match event {
            Event::AddPressed => *count += 1,
        }
        render()
    }

    fn view(&self, count: &u32) -> Node<Event> {
        let content = Column::new()
            .child(Text::new(format!("Count: {count}")).title())
            .child(Button::new("Add", Event::AddPressed).primary());
        Screen::new("Counter", content).into()
    }
}
```

## Try it

```sh
git clone https://github.com/everyrust/everyrust
cargo install --path everyrust/everyrust_cli
everyrust new my-app
```

Keep the cloned folder, because new apps use the crates in it. The README in `my-app`
says how to run the app on each platform.

## Learn more

- [everyrust](https://github.com/everyrust/everyrust): the framework, and where to start
- [UI guide](https://github.com/everyrust/everyrust/tree/main/everyrust_ui#readme): widgets, layout, themes, HTTP and storage, and the current limits
- [Examples](https://github.com/everyrust/everyrust/tree/main/examples)
- [Contributing](https://github.com/everyrust/everyrust/blob/main/CONTRIBUTING.md)

---

Everyrust is a fork of [Crux](https://github.com/redbadger/crux) by
[Red Badger](https://red-badger.com/) and the Crux contributors. It is an independent
project, and is not affiliated with or endorsed by Red Badger.
