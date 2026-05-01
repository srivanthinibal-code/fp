# Radar & AEW&CS Game

A tactical radar and Airborne Early Warning & Control System simulation game featuring aircraft detection, identification, and radar jamming warfare.

## 🎮 Gameplay

You operate an AEW&CS radar system tasked with detecting enemy aircraft, managing radar jamming threats, and coordinating air defense responses.

### Core Mechanics

**Radar Detection**
- 360° radar scope with 0-100 nautical mile range
- Real-time aircraft detection and tracking
- Signal-to-Noise Ratio affected by enemy jamming
- Adjustable radar frequency and power parameters

**Aircraft Classification**
- Detect three aircraft types: Fighters, Transports, Helicopters
- Classify contacts as Friend/Foe/Unknown
- Track altitude, speed, and threat level
- Risk penalties for misclassification

**Electronic Warfare**
- Enemy aircraft emit radar jamming signals
- Jamming creates radar clutter and degrades signal quality
- Deploy Electronic Counter Measures (ECM) to suppress jamming
- Adjust radar frequency to improve signal immunity

**Scoring System**
- Detection: +50 points
- Correct Classification: +100 points
- Incorrect Classification: -100 points
- ECM Deployment: +25 points
- Successful Interception: up to +300 points (based on threat level)

## 🎮 Controls

### Keyboard Controls
| Key | Action |
|-----|--------|
| **W/A** | Adjust radar frequency up/down |
| **S/D** | Adjust radar power down/up |
| **SPACE** | Deploy ECM countermeasures |
| **1** | Classify selected aircraft as Friend |
| **2** | Classify selected aircraft as Foe |
| **3** | Classify selected aircraft as Unknown |
| **ENTER** | Request fighter interception |
| **P** | Pause/Resume game |
| **CLICK** | Select target on radar scope |

### Mouse Controls
- Click on aircraft markers to select them for classification
- Selected aircraft are highlighted with orange outline

### UI Buttons
- **DEPLOY ECM**: Activate countermeasures (when ready)
- **FRIEND/FOE/UNKNOWN**: Classify selected target
- **REQUEST INTERCEPT**: Send fighter to intercept selected target
- **PAUSE**: Pause the game

## 📊 Radar Display

**Visual Elements**
- Green range rings at 25, 50, 75, 100 nautical miles
- Yellow markers for unclassified aircraft
- Green markers for friendly aircraft
- Red markers for hostile aircraft
- Orange jamming clouds around jamming aircraft
- Orange tracking lines for selected targets

**Status Information**
- Frequency (4000-6000 MHz): Adjust to avoid jamming
- Radar Power (50-100%): Affects detection range
- Signal-to-Noise Ratio: Indicates signal quality
- Jamming Level: Current enemy jamming intensity
- Radar Clutter: Clutter percentage from jamming
- ECM Status: Ready/Charging/Active

## 🎯 Strategy Tips

1. **Frequency Management**: Adjust frequency away from jamming aircraft to improve SNR
2. **Power Balance**: Increase power for better range, but higher power = more detectable
3. **ECM Timing**: Deploy ECM when jamming overwhelms your radar
4. **Target Selection**: Prioritize high-threat targets for interception
5. **Classification**: Correctly identify aircraft to gain bonus points
6. **ECM Recharge**: Wait for ECM to recharge between deployments

## 📁 Project Structure

```
├── index.html              # Main game interface
├── styles.css              # Game styling
├── package.json            # Dependencies
└── src/
    ├── index.js            # Entry point
    ├── GameEngine.js       # Main game loop
    ├── Aircraft.js         # Aircraft entity
    ├── RadarSystem.js      # Radar signal processing
    ├── RadarDisplay.js     # Canvas rendering
    └── GameState.js        # Game state management
```

## 🚀 Getting Started

### Prerequisites
- Modern web browser with HTML5 Canvas support
- Node.js (for local server)

### Installation

```bash
# Install dependencies
npm install

# Start local server
npm start
```

Then open `http://localhost:8000` in your browser.

### Running Without Server
You can also open `index.html` directly in a browser, though some features may be limited due to CORS restrictions.

## 🎮 Game Modes

Currently supports **Normal difficulty** with adjustable parameters:
- **Easy**: 3 enemies, 20% jamming, slower spawn rate
- **Normal**: 6 enemies, 50% jamming, standard spawn rate
- **Hard**: 10 enemies, 80% jamming, faster spawn rate

## 🔧 Technical Details

### Signal Processing
- SNR = (Power × Frequency Immunity × 30) - Noise Floor
- Noise Floor = Base (10 dB) + Jamming (0-30 dB)
- Signal Degradation = Jamming + Power Loss + Frequency Effect

### Aircraft Behavior
- Random patrol patterns with course adjustments
- Altitude and speed vary by aircraft type
- Jamming aircraft emit narrowband or wideband signals
- Threat level affects interception point value

### ECM System
- 100 power units maximum
- 30 units required for deployment
- 8 seconds active duration
- Recharges at 20 units/second when inactive

## 🎨 Visual Theme
Military radar terminal aesthetic with:
- Dark background (#0a0e27)
- Bright green text (#00ff00) for primary elements
- Color-coded threats and status
- Radar-style animations and effects

## 📝 License
MIT License - Feel free to modify and distribute

## 👨‍💻 Author
Created for AEW&CS game development

---

**Enjoy tactical radar operations!** 🛩️📡
