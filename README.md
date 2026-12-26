# Pharmacy-Frontend (TeleHealth Static Prototype)

![HTML5](https://img.shields.io/badge/HTML5-Static-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Responsive-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)

A static single-page HTML, CSS, and vanilla JavaScript prototype titled **TeleHealth — Virtual Appointments & e-Prescriptions**. It demonstrates a responsive five-section layout spanning Home, Patient, Doctor, Pharmacist, and Admin views with basic client-side DOM interactions.

---

## Key Features

- **Responsive Five-Section Layout (`index.html`, `index.css`):** Home, Patient, Doctor, Pharmacist, and Admin sections styled with CSS custom properties, Flexbox, Grid, and media queries.
- **Navigation Controls:** Smooth-scrolling links, mobile hamburger menu, and `Escape` key menu dismissal.
- **In-Memory Prescription Demo:** Submitting the e-prescription form appends entries directly to the Pharmacist DOM list with a **Mark Fulfilled** button that toggles visual fulfilled state.

---

## Technology Stack

- HTML5, CSS3, vanilla inline JavaScript, Google Fonts (`Inter`). Zero build tools or external frameworks.

---

## Project Structure

```text
Pharmacy-Frontend/
├── index.html                 # Single-page markup and inline JS (243 lines)
├── index.css                  # Responsive styles (92 lines)
└── README.md
```

---

## Prerequisites & Setup

No build step or environment variables are required.

```bash
git clone https://github.com/tarunkartikeya/Pharmacy-Frontend.git
cd Pharmacy-Frontend
```

Open `index.html` directly in any modern browser (or serve locally with VS Code Live Server / `python -m http.server`).

---

## Testing and Validation

- No automated tests exist. Source-code verified only.

---

## Known Security Issues and Limitations

1. **DOM XSS (`index.html:214`):** Prescription form submission interpolates raw user input (`pname`, `meds`) into `div.innerHTML` instead of using `textContent` or `createElement`.
2. **Mocked/Inactive Controls:** Zero backend or persistence (state resets on refresh). Appointment booking, consult start, and lab report buttons trigger browser `alert()` dialogs; Admin `Suspend` and `Edit` buttons have no click handlers; dashboard metrics are hardcoded.
3. **Broken Asset & Hygiene:** `index.html:12` references a missing `images/mybussinesslogo.png` favicon, and `.vscode/settings.json` is tracked in git.

---

## Future Improvements

- Replace `innerHTML` interpolation with safe DOM construction (`textContent`) to eliminate DOM XSS.
- Add the missing favicon asset, remove `.vscode/settings.json`, and connect form actions to persistent state or a backend API if expanded.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (1 commit).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
