# 🌌 3D Solar System Simulation

A comprehensive, interactive 3D solar system simulation built with vanilla JavaScript and Three.js, featuring realistic orbital physics, educational content, and spacetime deformation visualization.

## 🚀 Live Demo

**Current Deployment**: https://z8gmmlml0jbx.space.minimax.io

## ✨ Features

### 🌟 Core 3D Visualization
- **24 Celestial Bodies**: Sun + 8 planets + 15 major moons with accurate scaling
- **Realistic Orbital Physics**: NASA JPL orbital data with accurate periods and distances
- **Interactive 3D Scene**: Mouse/touch controls for exploration
- **Professional Lighting**: Sun as primary light source with point lighting
- **Smooth Animations**: 60fps orbital animations with configurable time scaling

### 🔍 Interactive Exploration
- **Search & Navigate**: Auto-complete search bar for all 24 celestial bodies
- **Click-to-Select**: Direct selection of planets and moons in 3D space
- **Fly-to Animations**: Smooth camera movements to selected destinations
- **Multiple Selection Methods**: Search, click, or use planet list

### 📚 Educational Content
- **Rich Context Panels**: Comprehensive information for each celestial body
- **200+ Educational Facts**: From 40 authoritative sources (NASA, ESA, JPL)
- **Current Space Missions**: Latest exploration programs and discoveries
- **Earth Comparisons**: Physical and environmental data
- **Historical Significance**: Discovery history and cultural importance

### 🎮 Advanced Controls
- **Time Controls**: Play/pause, speed adjustment (0.1x to 10x)
- **Display Toggles**: Orbit paths, labels, spacetime grid
- **Camera Controls**: Zoom, reset, view presets
- **Spacetime Deformation**: Einstein's general relativity visualization

### 🎨 Modern Design
- **Modern Minimalism Premium**: Clean, professional interface
- **Responsive Design**: Optimized for desktop, tablet, and mobile
- **Accessibility**: Keyboard navigation and ARIA compliance
- **Performance**: Optimized loading and smooth animations

## 🛠️ Technical Stack

- **Frontend**: Pure vanilla JavaScript (no frameworks)
- **3D Graphics**: Three.js for WebGL rendering
- **Data Sources**: NASA JPL Solar System Dynamics
- **Design System**: Modern Minimalism with Inter typography
- **Architecture**: Single HTML file deployment for maximum reliability

## 📊 Celestial Bodies Included

### Stars
- ☀️ **Sun** - Primary star with 8 planets and 15+ moons

### Planets
- **Mercury** - Smallest planet, extreme temperatures
- **Venus** - Hottest planet, thick atmosphere
- **Earth** - Our home planet with Moon
- **Mars** - Red planet with Phobos and Deimos
- **Jupiter** - Gas giant with 4 Galilean moons
- **Saturn** - Ringed planet with Titan and Enceladus
- **Uranus** - Ice giant with Titania and Oberon
- **Neptune** - Farthest planet with Triton

### Major Moons (15 total)
- **Earth's Moon** - Natural satellite
- **Mars**: Phobos, Deimos
- **Jupiter**: Io, Europa, Ganymede, Callisto
- **Saturn**: Titan, Enceladus, Rhea, Iapetus
- **Uranus**: Titania, Oberon
- **Neptune**: Triton
- **Pluto**: Charon

## 🚀 Quick Start

### Option 1: Direct Download
1. Download the `index.html` file from this repository
2. Open in any modern web browser
3. Explore immediately - no server required!

### Option 2: Local Development
1. Clone this repository:
   ```bash
   git clone https://github.com/fgferre/3d-solar-system-simulation.git
   ```
2. Open `index.html` in your web browser
3. Or serve with a local server:
   ```bash
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

## 🎮 How to Use

### Navigation
- **Rotate View**: Click and drag on the 3D scene
- **Zoom**: Mouse wheel or pinch gestures
- **Pan**: Shift + click and drag

### Search & Selection
- **Search Bar**: Type any celestial body name for auto-complete
- **Click Selection**: Directly click planets or moons in 3D space
- **Fly-to**: Selected bodies automatically center in view

### Controls
- **Time Control**: Play/pause orbital animations
- **Speed Slider**: Adjust animation speed from 0.1x to 10x
- **Show Orbits**: Toggle orbital path visibility
- **Show Labels**: Toggle body name labels
- **Spacetime Grid**: Toggle Einstein's relativity visualization

### Educational Content
- **Context Panel**: Right sidebar with rich information
- **Facts**: Fascinating discoveries and characteristics
- **Missions**: Current and historical space exploration
- **Comparisons**: Earth vs other celestial bodies

## 🎯 Use Cases

### Education
- **Students**: Learn about solar system structure and orbital mechanics
- **Teachers**: Interactive demonstrations in astronomy classes
- **Homework**: Research and exploration assignments

### Research & Development
- **Scientists**: Visualize orbital relationships and resonances
- **Engineers**: Study gravitational mechanics and trajectories
- **Developers**: Reference implementation for 3D space applications

### Entertainment
- **Space Enthusiasts**: Immersive exploration experience
- **Gaming**: Educational component or standalone experience
- **Museums**: Interactive displays and installations

## 🔬 Scientific Accuracy

### Data Sources
- **NASA JPL Solar System Dynamics** - Official orbital data
- **International Astronomical Union (IAU)** - Definitive parameters
- **European Space Agency (ESA)** - Mission and exploration data
- **40+ Authoritative Sources** - Cross-verified information

### Physics Implementation
- **Accurate Orbital Mechanics**: Real semi-major axes, eccentricities, periods
- **Realistic Scaling**: Separate distance (1e-9) and size (1e-6) scaling
- **Gravitational Physics**: Tidal effects and orbital resonances
- **Relativity Visualization**: Spacetime curvature demonstration

## 🔧 Technical Details

### Performance
- **Bundle Size**: 2436 lines of optimized vanilla JavaScript
- **Loading Speed**: Instant load with CDN Three.js
- **Frame Rate**: Consistent 60fps animations
- **Memory Usage**: Efficient WebGL resource management

### Browser Compatibility
- **Modern Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **WebGL Support**: Required for 3D rendering
- **Mobile Support**: Touch controls and responsive design
- **Accessibility**: Keyboard navigation and screen reader support

### Data Integration
- **4 JSON Datasets**: Celestial bodies, physics, educational content
- **Real-time Processing**: Dynamic content loading and updates
- **Cross-referenced**: Multiple authoritative sources for accuracy

## 📁 Project Structure

```
3d-solar-system-simulation/
├── index.html              # Main application (2436 lines)
├── README.md               # This file
├── data/                   # Astronomical datasets
│   ├── sun_and_planets.json    # 9 celestial bodies data
│   ├── major_moons.json        # 15 moons data
│   ├── physics_parameters.json # Orbital mechanics
│   └── educational_content.json # Rich educational facts
└── docs/                   # Design and development docs
    ├── design-specification.md
    ├── design-tokens.json
    └── content-structure-plan.md
```

## 🐛 Troubleshooting

### Common Issues
1. **3D Scene Not Loading**:
   - Ensure WebGL is enabled in your browser
   - Try refreshing the page or clearing cache
   - Check browser console for errors

2. **Performance Issues**:
   - Close other browser tabs to free memory
   - Reduce animation speed if needed
   - Try on a newer device/browser

3. **Mobile Issues**:
   - Use landscape orientation for best experience
   - Ensure touch controls are enabled
   - Pinch to zoom should work on all devices

### Browser Requirements
- **Minimum**: Chrome 70+, Firefox 65+, Safari 12+, Edge 79+
- **WebGL**: Version 1.0 or higher
- **JavaScript**: ES6 support required

## 📈 Future Enhancements

### Planned Features
- **Asteroid Belt**: Interactive asteroid field with individual selection
- **Comet Paths**: Extended orbital visualization
- **Mission Tracking**: Real-time spacecraft position updates
- **VR Support**: WebXR for immersive exploration
- **Multi-language**: Internationalization support

### Advanced Physics
- **Gravitational N-Body**: Full orbital perturbations
- **Atmospheric Effects**: Atmospheric scattering and haze
- **Seasonal Changes**: Axial tilt and seasonal effects
- **Tidal Forces**: Real-time tidal interactions

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- **NASA JPL** - Official solar system data and ephemerides
- **Three.js Community** - WebGL 3D graphics library
- **International Astronomical Union** - Definitive astronomical parameters
- **Space Agencies** - ESA, NASA, JAXA for mission and exploration data

## 📞 Support

For questions, issues, or contributions:
- **GitHub Issues**: Use for bug reports and feature requests
- **Discussions**: For general questions and ideas
- **Pull Requests**: Welcome for improvements and additions

---

**Built with ❤️ for space exploration and education**

*Last Updated: November 5, 2025*