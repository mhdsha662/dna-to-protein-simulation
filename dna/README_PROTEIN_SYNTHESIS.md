# From DNA to Protein: A Living Cell Simulation

**Created by: Shaheem**

An immersive, interactive 3D cellular simulation demonstrating the flow of genetic information from DNA to Protein inside a realistic eukaryotic cell environment.

## 🧬 Features

### Visual Quality
- **Physically Based Rendering (PBR)** with realistic materials
- **Volumetric lighting** for depth and atmosphere
- **Subsurface scattering** on membranes for organic appearance
- **Global illumination** and ambient occlusion
- **Cinematic focus shifts** between stages

### Scientific Stages

#### 1. Cell Environment
- Semi-transparent cell membrane with fluid motion
- Detailed cytoplasm with particle systems
- Nuclear envelope with visible pores
- Chromatin fibers in the nucleus
- Background organelles (mitochondria, ER)

#### 2. DNA Structure
- Ultra-detailed double helix with correct base pairing (A-T, C-G)
- Thermal motion animation
- Color-coded bases (Adenine: Red, Thymine: Blue, Cytosine: Green, Guanine: Yellow)

#### 3. Transcription
- RNA Polymerase enzyme visualization
- DNA unwinding (transcription bubble)
- Real-time mRNA synthesis
- 5' → 3' directionality shown
- mRNA with Uracil replacing Thymine (purple)

#### 4. mRNA Export
- mRNA detachment from DNA
- Travel through nuclear pore complex
- Smooth cinematic camera transitions
- Depth-of-field shifts from nucleus to cytoplasm

#### 5. Translation
- High-detail ribosome (large + small subunits)
- tRNA molecules with anticodons
- Codon-anticodon matching visualization
- Amino acids linking to form polypeptide chain
- Initiation, elongation, and termination phases

#### 6. Protein Folding
- Real-time folding animation
- Primary → Secondary → Tertiary structure transitions
- Alpha helix and beta sheet formation
- Physics-inspired folding motion
- Final functional protein display

## 🎮 Interactivity

### User Controls
- **Rotate**: Click and drag to rotate the view
- **Zoom**: Scroll to zoom in/out
- **Pan**: Right-click and drag to pan
- **Smooth damping**: Inertial camera for natural feel

### Control Panel Features
- **Animation Controls**: Play, Pause, Reset
- **Progress Slider**: Scrub through animations
- **Stage Selection**: Switch between all 6 stages
- **Show/Hide Labels**: Toggle educational annotations
- **Detailed View**: Toggle simplified vs detailed molecular visualization
- **Cinematic Mode**: Automatic camera movements and transitions

## 🎨 Technical Implementation

### Technology Stack
- **Framework**: Next.js 16 with App Router
- **3D Rendering**: Three.js + React Three Fiber
- **UI Components**: shadcn/ui component library
- **State Management**: Zustand
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript 5

### Performance Optimizations
- GPU-accelerated rendering pipeline
- Adaptive Level of Detail (LOD)
- Efficient particle systems (500+ particles)
- Optimized geometry and materials
- Smooth 60fps on mid-range hardware
- Client-side only (no backend required)

### Visual Effects
- Shader-based highlights for active molecules
- Procedural bond generation
- Micro-motions throughout (nothing static)
- Particle systems for cytoplasm simulation
- Custom material properties for biological realism

## 🔬 Scientific Accuracy

All biological processes are textbook correct:
- **DNA Base Pairing**: A pairs with T, C pairs with G
- **mRNA Synthesis**: Uracil replaces Thymine in RNA
- **Directionality**: 5' → 3' synthesis direction maintained
- **Ribosome Structure**: Large and small subunits
- **tRNA Function**: Anticodon-codon matching shown
- **Protein Folding**: Sequential structure formation demonstrated

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ or Bun
- Modern web browser with WebGL 2.0 support

### Installation

```bash
# Install dependencies
bun install

# Run development server
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the simulation.

### Building for Production

```bash
# Build for deployment
bun run build

# Start production server
bun run start
```

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx              # Main application page
│   ├── layout.tsx            # Root layout
│   └── globals.css           # Global styles
├── components/
│   ├── cell-scene.tsx         # Main 3D scene orchestration
│   ├── cell-membrane.tsx      # Cell membrane with fluid motion
│   ├── nucleus.tsx            # Nuclear envelope and organelles
│   ├── dna-helix.tsx          # DNA double helix with base pairs
│   ├── transcription-bubble.tsx # RNA polymerase and mRNA synthesis
│   ├── mrna-exporter.tsx      # mRNA export through nuclear pore
│   ├── ribosome.tsx           # Translation at ribosome
│   ├── protein-folder.tsx     # Protein folding animation
│   ├── particle-system.tsx    # Cytoplasm particle effects
│   ├── camera-controller.tsx   # Cinematic camera movements
│   ├── control-panel.tsx      # UI controls panel
│   └── loading-spinner.tsx    # Loading state component
├── hooks/
│   └── use-simulation.ts      # Simulation state management
└── lib/
    ├── utils.ts               # Utility functions
    └── db.ts                  # Database client (not used)
```

## 🎯 Usage Guide

### Navigating Stages

1. **Click the menu icon** (bottom-left) to open the control panel
2. **Select a stage** from the list:
   - Cell Environment - Overview of the cell
   - DNA Structure - Double helix in nucleus
   - Transcription - mRNA synthesis
   - mRNA Export - Through nuclear pore
   - Translation - Protein synthesis
   - Protein Folding - Final 3D structure

3. **Control animations**:
   - Play/Pause button
   - Progress slider to scrub through
   - Reset to restart

4. **Customize view**:
   - Toggle labels on/off
   - Switch between detailed/simplified view
   - Enable cinematic mode for automatic camera movements

### Educational Features

- Each stage includes informative labels
- Color-coded molecules for easy identification
- Real-time visualization of biological processes
- Suitable for educational presentations

## 🌟 Design Highlights

### Color Palette
- **Biological greens**: Primary biological tones
- **Cyans and teals**: Membrane and cytoplasm
- **Purple accents**: RNA-related structures
- **Warm oranges**: Enzymes and ribosomes
- **Deep blacks**: Background for contrast

### UI/UX
- Dark mode only for research-grade aesthetic
- Minimal floating control panel
- Smooth UI animations and transitions
- Clean scientific typography
- Zero visual clutter
- Professional research tool appearance

## 📊 Performance

- **Frame Rate**: Stable 60fps on modern hardware
- **Optimization**: Adaptive LOD and efficient rendering
- **Memory**: Optimized for browser usage
- **Compatibility**: Modern browsers (Chrome, Firefox, Safari, Edge)

## 🎓 Educational Applications

- Biology classroom demonstrations
- Interactive learning for students
- Molecular biology visualization
- Protein synthesis explanation
- Cellular processes education

## 🔮 Future Enhancements

Potential additions:
- More detailed organelle structures
- Interactive quizzes
- Additional cellular processes (mitosis, meiosis)
- VR/AR support
- Multi-language labels
- Audio explanations

## 📄 License

This project is created for educational purposes.

## 👨‍💻 Author

**Shaheem**

*Creating premium, interactive educational simulations that make complex biology accessible and engaging.*

---

**Note**: This simulation demonstrates the central dogma of molecular biology (DNA → RNA → Protein) in a scientifically accurate, visually stunning, and educationally valuable way.
