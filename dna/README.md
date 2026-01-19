# From DNA to Protein: 3D Cellular Simulation

**Created by Shaheem** | [Live Demo](#) | [Deploy Guide](./DEPLOY_NETLIFY.md)

A premium, cinematic-quality 3D visualization of the central dogma of molecular biology. Interactively explore how genetic information flows from DNA to Protein within a living eukaryotic cell.

## ✨ Features

### High-End 3D Rendering
- **Physically Based Rendering (PBR)** with realistic materials
- **ACES Filmic Tone Mapping** for cinematic colors
- **Environment mapping** with realistic reflections
- **Advanced lighting**: Directional, point, spot, and ambient lights
- **Organic materials**: MeshDistortMaterial for fluid-like membranes
- **Bioluminescence**: Emissive properties for biological glow

### Six Interactive Stages
1. 🔬 **Overview** - Cell environment with 1500+ particles
2. 🧬 **DNA** - Double helix with color-coded base pairs
3. 📝 **Transcription** - RNA Polymerase synthesizing mRNA
4. 🚀 **Export** - mRNA transport through nuclear pore
5. ⚙️ **Translation** - Ribosome with tRNA and amino acids
6. 🔄 **Folding** - Protein 3D structure formation

### User Interface
- **Glass-morphism design** with backdrop blur
- **Stage selector** with emoji icons
- **Play/Pause/Reset** controls
- **Progress slider** (0-100%)
- **Labels toggle** for educational information
- **Detailed view toggle** for complexity control
- **Framer Motion animations** throughout
- **"Created by Shaheem"** attribution

### Interactivity
- **Orbit controls**: Rotate, pan, zoom with damping
- **Camera transitions**: Smooth cinematic movements
- **Progress scrubbing**: Drag to control animation
- **Stage navigation**: Click to switch between processes
- **Toggle UI elements**: Show/hide labels and details

## 🚀 Quick Start

### Live Demo
Visit the deployed site to explore the simulation.

### Local Development

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/dna-to-protein-simulation.git
cd dna-to-protein-simulation

# Install dependencies
bun install

# Run development server
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📦 Deployment

### Deployed on Netlify

This project is deployed and hosted on Netlify:
- **Global CDN** for fast loading
- **HTTPS** security
- **Auto-deploys** on git push
- **Free hosting** on Netlify tier

### Deploy Your Own Copy

Follow the [DEPLOY_NETLIFY.md](./DEPLOY_NETLIFY.md) guide to deploy your own copy in 3-5 minutes.

**Quick Deploy:**
1. Push code to GitHub
2. Connect repository to Netlify
3. Netlify auto-builds and deploys

## 🏗️ Architecture

### Clean Project Structure

```
src/
├── app/
│   └── page.tsx                    # Main application
├── store/
│   └── simulation.ts               # Zustand state management
├── components/
│   ├── 3d/                        # 3D rendering
│   │   ├── Scene3D.tsx            # Scene orchestrator
│   │   ├── CameraSystem.tsx        # Camera control
│   │   ├── CellEnvironment.tsx     # Cell & particles
│   │   ├── DNAHelix.tsx          # DNA structure
│   │   ├── TranscriptionScene.tsx  # Transcription
│   │   ├── ExportScene.tsx        # mRNA export
│   │   ├── TranslationScene.tsx    # Translation
│   │   ├── FoldingScene.tsx       # Protein folding
│   │   └── Labels.tsx            # HTML labels
│   └── ui/                        # UI components
│       ├── Interface.tsx           # Main UI
│       ├── StageSelector.tsx       # Stage nav
│       ├── PlaybackControls.tsx    # Play/pause
│       ├── ToggleControls.tsx      # Toggles
│       └── ProgressIndicator.tsx   # Progress bar
```

### Technology Stack

- **Framework**: Next.js 16 with App Router
- **3D Engine**: Three.js + React Three Fiber
- **UI Components**: shadcn/ui + Framer Motion
- **State Management**: Zustand
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript 5 (strict mode)
- **Hosting**: Netlify (CDN)

## 🎯 How to Use

### Navigation
1. **Stage Buttons** (top-right) - Switch between 6 stages
2. **Play/Pause** (bottom-left) - Control animation
3. **Reset** - Return to overview
4. **Progress Slider** (bottom) - Scrub through animation
5. **Toggle Labels** (bottom-right) - Show/hide info
6. **Toggle Detailed** (bottom-right) - Change complexity

### 3D Controls
- **Rotate**: Click and drag
- **Zoom**: Scroll wheel
- **Pan**: Right-click and drag

## 🔬 Scientific Accuracy

### Biological Processes
- ✓ **DNA**: Correct double helix with A-T, C-G base pairing
- ✓ **Transcription**: RNA Polymerase, DNA unwinding, 5'→3' synthesis
- ✓ **mRNA**: Uracil replaces Thymine
- ✓ **Translation**: Ribosome subunits, tRNA, codon-anticodon matching
- ✓ **Protein Folding**: Primary → Secondary → Tertiary progression

### Educational Value
- Textbook-correct biological processes
- Color-coded molecules for clarity
- Real-time visualization of complex processes
- Suitable for biology education

## 📊 Performance

### Optimizations
- **Client-side only**: No server overhead
- **Static export**: Instant CDN delivery
- **PBR materials**: Efficient rendering pipeline
- **useMemo caching**: Expensive calculations cached
- **Conditional rendering**: Components only render when needed
- **DPR limiting**: 1-2x for quality/performance balance

### Metrics
- **Target FPS**: 60
- **Build Time**: ~2-3 minutes on Netlify
- **Load Time**: <2s on modern connections
- **Memory**: ~200MB (varies by device)

## 🎨 Design

### Color Palette
- **DNA**: Indigo backbone, multicolor bases (A-red, T-teal, C-green, G-yellow)
- **RNA Polymerase**: Orange/coral for visibility
- **mRNA**: Purple backbone, same base colors
- **Ribosome**: Emerald/teal for biological feel
- **tRNA**: Pink/magenta for contrast
- **Proteins**: Rainbow of colors for amino acid variety

### Visual Principles
- **Dark mode**: Professional research aesthetic
- **High contrast**: Clear visibility
- **Smooth animations**: Frame-rate independent
- **Minimal UI**: Essential controls only
- **Glass-morphism**: Modern interface

## 📝 License

Created by **Shaheem** for educational purposes.

## 🙏 Credits

**From DNA to Protein: A Living Cell Simulation**

Created with passion for science education and high-end web visualization.

*Designed by Shaheem | Built with excellence* 🧬✨

---

## 📚 Additional Documentation

- [DEPLOY_NETLIFY.md](./DEPLOY_NETLIFY.md) - Complete deployment guide
- [QUICK_DEPLOY.md](./QUICK_DEPLOY.md) - Quick start deployment
- [README_HIGH_END.md](./README_HIGH_END.md) - Technical specifications

---

**Live on Netlify | Created by Shaheem | Interactive 3D Simulation**
