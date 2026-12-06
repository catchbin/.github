# catchbin

**catchbin was a webhook inspector with persistence.** It gave you a permanent webhook URL that caught every event, so Stripe, GitHub or any other provider always got a fast answer, even when your laptop was closed. You could inspect each event, replay it, forward it to localhost, and debug signature failures.

> **catchbin is discontinued.** The project stopped on 2026-10-31 without launching. The `catchbin.io` service does not exist. The repositories below are kept for reference only and are not maintained.

## 👉 [See what it was: showcase.catchbin.io](https://showcase.catchbin.io/)

The **showcase** is a live demonstration of the finished product. Open it to see the dashboard, captured events, replay and signature diagnostics working.

## Public repositories

| Repository | What it holds |
| :--- | :--- |
| [`cli`](https://github.com/catchbin/cli) | Prebuilt releases of the `catchbin` command-line tool. Archived. |
| [`homebrew-tap`](https://github.com/catchbin/homebrew-tap) | The retired Homebrew tap for the CLI. Archived. |

## What catchbin did

- **Permanent URLs.** One webhook URL per endpoint, caught around the clock.
- **Capture and inspect.** Every event stored with its headers and payload.
- **Replay.** Send any captured event again, to any target.
- **Forward to localhost.** The CLI streamed captured events to your local server and showed the response code and latency.
- **Signature diagnostics.** Find out why a provider's signature check failed.

## Who ran it

catchbin was a product name. [Opening Move Pty Ltd](https://catchbin.io/contact) operated it.
