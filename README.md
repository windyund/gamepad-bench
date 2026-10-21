<p align="center">
  <img src="./assets/icon.png" width="112" height="112" alt="Gamepad Bench icon">
</p>

<h1 align="center">Gamepad Bench</h1>

<p align="center">
  A free browser test bench for controller drift, buttons, triggers, deadzone and polling rate.
</p>

<p align="center">
  <a href="https://gamepadbench.com/"><strong>Open Gamepad Bench →</strong></a>
  ·
  <a href="https://gamepadbench.com/privacy">Privacy</a>
  ·
  <a href="mailto:support@gamepadbench.com">Contact</a>
</p>

![Gamepad Bench browser controller diagnostics](./assets/gamepad-bench-hero.png)

## What is Gamepad Bench?

[Gamepad Bench](https://gamepadbench.com/) is a focused, browser-based controller diagnostic tool. Connect a compatible gamepad through USB or Bluetooth, press any controller button, and inspect the inputs exposed by your browser—without installing software or creating an account.

It is useful when you need to answer practical questions before changing settings, opening a controller, returning it, or buying a replacement:

- Are either of the sticks drifting while untouched?
- Does every button register and release correctly?
- Do the analog triggers reach their expected range?
- What deadzone is large enough to contain resting noise?
- Is the browser receiving input updates consistently?
- Does the browser expose vibration for this controller?

## Live tools

| Tool | What it helps you inspect |
| --- | --- |
| [Gamepad tester](https://gamepadbench.com/) | Sticks, buttons, triggers, deadzone, rumble and observed rate in one view |
| [Stick drift test](https://gamepadbench.com/stick-drift-test) | Resting position, drift direction and distance from center |
| [Controller deadzone test](https://gamepadbench.com/controller-deadzone-test) | Visual deadzone threshold comparison |
| [Controller polling rate test](https://gamepadbench.com/controller-polling-rate-test) | Repeatable browser-observed input update rate |
| [Xbox controller test](https://gamepadbench.com/xbox-controller-test) | Xbox button, trigger, stick and rumble checks |
| [PS5 controller drift test](https://gamepadbench.com/ps5-controller-drift-test) | DualSense stick and input diagnostics |

## What you can see

![Live Gamepad Bench diagnostics showing stick drift, input mapping and observed rate](./assets/live-diagnostics.png)

- Live left- and right-stick position
- Distance from center and drift indication
- Adjustable deadzone threshold
- Exposed buttons and analog trigger values
- Standard or browser-specific input mapping
- Browser-observed polling-rate estimate
- Rumble test when the browser and controller expose it

## How to test

1. Open [gamepadbench.com](https://gamepadbench.com/) in desktop Chrome or Edge.
2. Connect one controller through a data-capable USB cable or Bluetooth.
3. Press any controller button while the page is focused.
4. Leave both sticks untouched for several seconds, then move and release them.
5. Press every button and slowly pull each analog trigger.
6. Repeat the same test before and after changing a cable, port, connection mode or game setting.

![Gamepad Bench stick drift test connection flow](./assets/stick-drift-test.png)

## Compatibility

Gamepad Bench works with controllers exposed through the browser's [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API). Desktop Chrome and Edge generally provide the broadest support.

Exact mapping, vibration and connection behavior can vary by controller, operating system, browser and USB/Bluetooth mode. Xbox, DualSense, Switch Pro and generic controllers may work, but compatibility is determined by what the local browser exposes.

## Privacy and measurement boundaries

- Controller axes, buttons and timestamps are processed locally in the browser.
- Raw controller input is not uploaded by Gamepad Bench.
- No account, payment or software installation is required.
- The polling-rate result is a browser-observed estimate, not a measurement of USB hardware polling or end-to-end input latency.
- Gamepad Bench is read-only diagnostic software. It does not repair drift, rewrite firmware or calibrate a controller.

## Feedback and compatibility reports

Real controller reports help improve mappings and instructions. You can:

- [Open a compatibility or bug report](../../issues/new/choose)
- Email [support@gamepadbench.com](mailto:support@gamepadbench.com)
- Include the controller model, operating system, browser version and USB/Bluetooth connection mode

See [SUPPORT.md](./SUPPORT.md) for a short troubleshooting checklist before reporting a problem.

## Articles

- [Gamepad Bench: Test Your Controller Online Without Installing Software](./docs/gamepad-bench-introduction.md)
- [Gamepad Bench 中文介绍：无需安装软件的在线手柄测试工具](./docs/gamepad-bench-introduction-zh.md)

## About this repository

This is the public showcase and feedback repository for Gamepad Bench. It intentionally does not contain the production application's source code.

The best ways to support the project are to test a real controller, report an incorrect mapping, and share [gamepadbench.com](https://gamepadbench.com/) with players or repair communities who need a quick diagnostic check.
