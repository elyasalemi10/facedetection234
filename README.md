# Face Detection Standalone

This is a completely independent face detection application that runs without any external dependencies.

## Features

- Real-time face detection
- Age estimation
- Gender recognition  
- Emotion analysis
- Facial landmark detection
- Blue theme matching the main website

## Setup

1. **Download model files:**
   ```bash
   # If you have Node.js installed:
   node setup.js
   
   # OR download manually from:
   # https://github.com/justadudewhohacks/face-api.js/tree/master/weights
   ```

2. **Model files needed in the `models/` folder:**
   - `tiny_face_detector_model-shard1`
   - `face_landmark_68_model-shard1`
   - `face_recognition_model-shard1`
   - `face_recognition_model-shard2`
   - `age_gender_model-shard1`
   - `face_expression_model-shard1`

## How to Use

1. **Open the application:**
   - Simply open `index.html` in any modern web browser
   - Or serve it with a local web server (recommended)

2. **Using a local server:**
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Then visit: http://localhost:8000
   ```

3. **Grant camera permissions when prompted**

4. **The detection will start automatically**

## Files Structure

```
detection/
├── index.html          # Main application file
├── README.md           # This file
└── models/             # Face-API.js model files
    ├── tiny_face_detector_model-*
    ├── face_landmark_68_model-*
    ├── face_recognition_model-*
    ├── age_gender_model-*
    └── face_expression_model-*
```

## Technical Details

- **Framework**: Vanilla JavaScript (no React/dependencies)
- **Face Detection**: Face-API.js library (loaded from CDN)
- **Styling**: Custom CSS with blue theme
- **Models**: Local copies of all required AI models
- **Performance**: Optimized for ~10fps detection rate

## Browser Compatibility

- Chrome 80+
- Firefox 75+
- Safari 14+
- Edge 80+

## Privacy

- All processing happens locally in your browser
- No data is sent to external servers
- Camera access is only used for real-time detection
