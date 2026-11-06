# ⚙️ Installation

This page explains how to set up **Zombie Survival HQ** on your computer.

**On this page:** [Requirements](#requirements) · [Setup steps](#setup-steps) · [Troubleshooting](#troubleshooting)

---

## Requirements

Before you begin, make sure you have:

| Requirement | Notes |
| --- | --- |
| [Git](https://git-scm.com/) | Used to download (clone) the project |
| [Node.js](https://nodejs.org/) | The LTS version is recommended. npm is included with it |
| A modern web browser | Such as Chrome, Firefox, Safari or Edge |
| A code editor (optional) | Such as Visual Studio Code |

To check that Git and Node.js are installed, run these in your terminal. Each should print a version number:

```bash
git --version
node --version
npm --version
```

## Setup steps

**1. Clone the repository**

```bash
git clone https://github.com/mr-boris-u/VCC_3.git
```

**2. Move into the project folder**

```bash
cd VCC_3
```

**3. Install the dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm start
```

**5. Open the platform**

Go to `http://localhost:3000` in your web browser. You should see the Zombie Survival HQ start screen.

To stop the server, go back to the terminal and press **Ctrl + C**.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `command not found: git` or `node` | The tool isn't installed, or your terminal needs restarting. Install it, then open a new terminal window |
| `npm install` shows errors | Make sure you are inside the `VCC_3` folder, then run `npm install` again |
| Port 3000 is already in use | Close the other program using that port, or stop any other running server with **Ctrl + C** |
| The page doesn't load | Check that the terminal running `npm start` is still open and shows no errors |

---

⬅️ [Home](Home) · **Next:** [Usage ➡️](Usage)
