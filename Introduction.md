Introduction
============

Stylet is a minimal, but powerful, MVVM framework inspired by [Caliburn.Micro](https://caliburnmicro.codeplex.com). Its intention is to cut down on the complexity and magic even further, to allow people (coworkers) unfamiliar with any MVVM framework to get up to speed more quickly.

A brief feature list is shown below:

#### A View-Model-First approach

#### Actions

The ICommand interface which WPF uses is powerful but a bit clunky and unintuitive. It doesn't seem right that actions to be taken by your ViewModel in response to things like button clicks should be represented as properties, rather than methods. A simple `<Button Command="{s:Action DoSomething}"/>` will cause `DoSomething()` on your ViewModel to be called every time the button is clicked. Additionally, if you have a bool property called `DoSomething`, that will be observed and used to tell whether the button should be enabled or disabled.

Actions also work with events, allowing you to do things like `<Button MouseEnter="{s:Action DoSomethingElse}"/>`.

#### Screens and Conductors

