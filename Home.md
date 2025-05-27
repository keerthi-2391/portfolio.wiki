
// File: src/index.js
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

// File: src/index.css
@tailwind base;
@tailwind components;
@tailwind utilities;

// File: src/App.js
import React from "react";
import About from "./components/About";
import Projects from "./components/Projects";
import Skills from "./components/Skills";

function App() {
  return (
    <div className="bg-white text-gray-800 font-sans">
      <header className="text-center p-6 shadow-md bg-blue-100">
        <h1 className="text-3xl font-bold">Biomedical Portfolio</h1>
        <p className="text-md mt-2">Bridging Healthcare and Technology</p>
      </header>
      <main className="p-6 max-w-4xl mx-auto">
        <About />
        <Projects />
        <Skills />
      </main>
    </div>
  );
}

export default App;

// File: src/components/About.js
import React from "react";

function About() {
  return (
    <section className="my-8">
      <h2 className="text-xl font-semibold mb-2">About Me</h2>
      <p>
        I am a Biomedical Engineering student at SRM Institute of Science and Technology,
        passionate about integrating technology and healthcare. I focus on R&D, design,
        and implementation of biomedical devices to solve medical challenges.
      </p>
      <p className="mt-2">
        Currently working on projects like a Sleep Apnea Detector, Mini ECG, and other innovative
        health monitoring tools. Former Head of HR at Yuci. Proficient in biomedical design
        software and known for strong time management and ideation skills.
      </p>
    </section>
  );
}

export default About;

// File: src/components/Projects.js
import React from "react";

function Projects() {
  return (
    <section className="my-8">
      <h2 className="text-xl font-semibold mb-2">Projects</h2>
      <ul className="list-disc list-inside space-y-2">
        <li><strong>Sleep Apnea Detector:</strong> Monitors irregular breathing patterns during sleep.</li>
        <li><strong>Mini ECG:</strong> Compact electrocardiogram prototype for basic heart monitoring.</li>
        <li><strong>Other Mini Projects:</strong> Includes circuit designs and health monitoring tools.</li>
      </ul>
    </section>
  );
}

export default Projects;

// File: src/components/Skills.js
import React from "react";

function Skills() {
  return (
    <section className="my-8">
      <h2 className="text-xl font-semibold mb-2">Skills</h2>
      <ul className="list-disc list-inside space-y-1">
        <li>3D Slicer, Altium Designer, EasyEDA, KiCad, LTspice</li>
        <li>Time Management, R&D, Biomedical Device Design</li>
        <li>Team Leadership, Communication, Project Ideation</li>
      </ul>
    </section>
  );
}

export default Skills;

// File: tailwind.config.js
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};

// File: package.json (relevant parts)
{
  "name": "biomedical-portfolio",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-scripts": "^5.0.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
