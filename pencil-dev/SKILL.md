---
name: pencil-dev
description: Guidance for using the Pencil (pencil.dev) Cursor/VS Code extension to generate .open files into a project.
---

# pencil-dev

Instructions for guiding users to use the Pencil (pencil.dev) extension in Cursor/VS Code to generate `.open` files into their project using natural language.

## When to use

Use this skill when the user:

- Wants to generate UI wireframes or mockups in Pencil from within Cursor/VS Code
- Mentions the Pencil (pencil.dev) extension and asks how to use it
- Wants `.open` files generated into their project via Pencil

## Instructions

1. Confirm the user has installed the **Pencil** extension by **High Agency (pencil.dev)** in Cursor/VS Code.
2. Explain the **standard flow**:
   - Open the extension panel (Pencil view).
   - Use **natural language** to request a UI (e.g., “生成一个登录页面，调用 Pencil”).
   - Pencil generates a `.open` file into the current project.
3. If they prefer the command palette:
   - Ask them to open the command palette and search for “Pencil”.
   - If they don’t see commands, advise reloading the window and verifying the extension is enabled.
4. Ask where they want the `.open` file placed (folder/path) and what UI they want (screen type, components, style).
5. Provide a concise prompt template they can paste, e.g.:
   - “生成一个移动端登录页，包含邮箱/密码输入框、登录按钮、忘记密码链接，风格简洁。输出为 .open 文件到 /design/。”
6. If the output is unclear or wrong, iterate by refining the prompt with specific layout, typography, spacing, and component details.

## Notes

- This skill **does not** call an API/CLI. It guides users to operate the Pencil extension interactively.
- If the user needs automation, request official Pencil API/CLI documentation before attempting integration.
