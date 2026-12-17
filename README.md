# NeuroOS — Heterogeneous Computing Simulator

NeuroOS is a deterministic, simulation-based educational project designed to investigate heterogeneous computing architectures involving CPUs, GPUs, and NPUs.

### Research Question

Under what workload and system conditions does adding an NPU to a CPU + GPU architecture improve estimated performance or energy efficiency, and when does offloading overhead outweigh the benefit?

The project uses simulation rather than physical hardware benchmarking to explore workload distribution, computational performance, and accelerator offloading overhead.

---

## 1. Project Setup

### Prerequisites

Before running NeuroOS, install:

- [Node.js](https://nodejs.org/) (LTS version recommended).
- npm (included with Node.js).
- A modern web browser (Chrome, Edge, or Firefox).

### Step 1: Download the Project

1. Download the NeuroOS ZIP file from this repository.
2. Locate the downloaded ZIP file.
3. Right-click and select **Extract All**.
4. Extract the project into your preferred directory.

### Step 2: Open the Project

Open the extracted NeuroOS folder in Visual Studio Code.

Make sure you are inside the main project directory containing `package.json`.

Your project structure should resemble:

```text
NeuroOS/
│
├── public/
├── src/
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

*The exact folder structure may vary depending on the project version.*

---

## 2. Install Dependencies

Open the VS Code terminal:

**Terminal → New Terminal**

Execute:

```bash
npm install
```

This installs the dependencies required to run NeuroOS.

**Windows PowerShell users:** If you encounter an execution policy error, use:

```powershell
npm.cmd install
```

---

## 3. Run NeuroOS Locally

After installing dependencies, execute:

```bash
npm run dev
```

If you are using Windows PowerShell:

```powershell
npm.cmd run dev
```

Vite will start the local development server.

Open the URL displayed in your terminal. The default address is:

```text
http://localhost:5173
```

NeuroOS should now be accessible through your browser.

**Note:** Keep the terminal running while using the application. Closing it stops the development server.

---

## 4. Production Build

To generate an optimized production version, execute:

```bash
npm run build
```

For Windows PowerShell:

```powershell
npm.cmd run build
```

The production files will be generated inside:

```text
dist/
```

These files can be deployed using platforms such as Vercel, Netlify, or GitHub Pages.

---

## 5. Run the Production Build Locally

To preview the production build, execute:

```bash
npm run preview
```

For Windows PowerShell:

```powershell
npm.cmd run preview
```

Open the local URL displayed in the terminal.

---

## 6. Troubleshooting

| Problem | Solution |
|---|---|
| `npm is not recognized` | Install Node.js and restart VS Code. |
| PowerShell execution policy error | Use `npm.cmd` instead of `npm`. |
| Missing dependencies | Execute `npm install` again. |
| `package.json` not found | Navigate to the correct project directory. |
| Port 5173 already in use | Vite will generally select another available port. |
| Build failure | Run `npm run build` and inspect the reported errors. |

---

## 7. Technology Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- Framer Motion
- Lucide React

---

## 8. Project Purpose

NeuroOS explores the role of heterogeneous computing in modern AI workloads.

Rather than assuming that dedicated AI hardware always improves performance, the simulator investigates the conditions under which specialized acceleration provides meaningful benefits.

The project is intended for educational exploration, architectural comparison, and simulation-based research.

---

## 9. Important Notes

- NeuroOS is a simulation-based project.
- Results represent simulated estimates, not measurements from physical CPU, GPU, or NPU hardware.
- Actual performance depends on hardware architecture, memory bandwidth, workload characteristics, software optimization, and scheduling overhead.

---

**NeuroOS — Exploring the Future of Heterogeneous Computing.**
