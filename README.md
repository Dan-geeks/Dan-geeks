<div align="center">

<img src="banner.svg" alt="Daniel: developer tools, mobile apps, backends" width="100%">

<br><br>

<img src="icons/python.svg" alt="Python" title="Python" width="48" height="48"> <img src="icons/rust.svg" alt="Rust" title="Rust" width="48" height="48"> <img src="icons/dart.svg" alt="Dart" title="Dart" width="48" height="48"> <img src="icons/flutter.svg" alt="Flutter" title="Flutter" width="48" height="48"> <img src="icons/typescript.svg" alt="TypeScript" title="TypeScript" width="48" height="48"> <img src="icons/javascript.svg" alt="JavaScript" title="JavaScript" width="48" height="48"> <img src="icons/react.svg" alt="React" title="React" width="48" height="48"> <img src="icons/supabase.svg" alt="Supabase" title="Supabase" width="48" height="48"> <img src="icons/c.svg" alt="C" title="C" width="48" height="48"> <img src="icons/csharp.svg" alt="C#" title="C#" width="48" height="48"> <img src="icons/linux.svg" alt="Linux" title="Linux" width="48" height="48"> <img src="icons/git.svg" alt="Git" title="Git" width="48" height="48"> <img src="icons/github.svg" alt="GitHub" title="GitHub" width="48" height="48">

</div>

---

## 🚀 Featured: qnx-doctor

<table>
<tr>
<td>

**[qnx-doctor](https://github.com/Dan-geeks/qnx-doctor)** is a command-line tool that gets Linux code ready for **QNX 8.0**, the real-time OS used in cars, robots and medical devices.

- 🩺 **`env`**: checks your QNX SDP shell and prints the exact fix for every failure
- 🔎 **`scan`**: finds Linux-only code (epoll, inotify, `<linux/...>`, `/proc`) and gives the QNX replacement with a doc link
- 🛠️ **`fix`**: rewrites Makefiles for the `qcc` toolchain
- ✅ All **25 rules verified on a real QNX 8.0 target** (QEMU), not just copied from the docs
- 🏆 Entry in the **QNX Global Hackathon 2026**

[▶ Watch the demo](https://youtu.be/yRBFICF-6D8) · [Source on GitHub](https://github.com/Dan-geeks/qnx-doctor) · [Devpost entry](https://devpost.com/software/qnx-doctor-agdjs5)

</td>
</tr>
</table>

---

## 🧰 Working in large codebases

| Where | What I did |
|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) (Rust engine) | Found that the shared HTTP parser accepted incomplete chunked uploads and malformed separators. Reproduced it, required CRLF delimiters and a complete trailer section, and added four regression tests. [Commit](https://github.com/Dan-geeks/impeccable/commit/ebdfd4fbf0e3e4039d44fa30d8ffadab6b9a257f) |
| [openai/codex](https://github.com/openai/codex) (Rust, multi-crate) | Maintain a fork that adds saved accounts and auto-switching. Fixed refresh-token loss and account-switch races, and rebase on upstream regularly. |
| [qnx-doctor](https://github.com/Dan-geeks/qnx-doctor) | Python + Rust CLI with 25 rules, each checked on a real QNX 8.0 target. |

---

## 🛠️ More public work

| | Project | What it is |
|---|---|---|
| 🛒 | [techtrustkenya](https://github.com/Dan-geeks/techtrustkenya) | React + Supabase marketplace with escrow and mobile-money (STK push) payments · [live site](https://dan-geeks.github.io/techtrustkenya/) |
| 💸 | [Daraja_pay](https://github.com/Dan-geeks/Daraja_pay) | DarajaPay CLI: trigger M-Pesa STK pushes and check payments from the terminal, with a built-in MCP server for AI agents |
| 📱 | [juamtaa-privacy-policy](https://github.com/Dan-geeks/juamtaa-privacy-policy) | Privacy policy site for the JuaMtaa Android app |

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dan-geeks/Dan-geeks/output/github-snake-dark.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Dan-geeks/Dan-geeks/output/github-snake.svg">
</picture>

</div>
