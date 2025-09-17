AI-Assisted AesthetiQR
Author: Abdul Samad Syed

Abstract
QR codes are widely used for marketing, events, and branding, but conventional designs often disrupt the visual aesthetics of posters or product packaging. AI-Assisted AesthetiQR leverages computer vision and AI to automatically analyze a background image, extract dominant colors, classify textures, detect safe zones for placement, and generate an AI-ready design prompt. This ensures QR codes are visually harmonious, context-aware, and fully scannable.
Tech Stack
- Python
- OpenCV (image processing, edge detection, Laplacian variance)
- scikit-learn (KMeans clustering for dominant colors)
- Webcolors (mapping RGB to human-readable color names)
- Matplotlib (visualization of colors, safe zones, edges)
- Pillow (image handling)
- Google Colab (interactive development environment)
Pipeline Overview
1. Upload Image
2. Extract Colors & Textures
3. Detect Safe Zones
4. Generate AI Design Prompt
Pipeline Diagram:
Uploaded Image -> Color & Texture Extraction -> Safe Zone Detection -> AI QR Design Prompt -> Designer/QR Generator
Demo / Sample Output
- Dominant Colors: Cyan, Light Gray, Forest Green
- Detected Texture: Medium-textured
- Suggested Style: Wood or plaster
- Safe Placement: Top-right corner
- AI Prompt Example: "Generate a QR code with thin geometric lines, blended into a plaster-textured background. Dominant colors: cyan, light gray, forest green. Texture: medium-textured. Ensure high contrast so the QR code is scannable. Optional artistic touches matching the background style."
Use Cases
- Marketing posters
- Event flyers
- Product packaging & branding
- Digital art & immersive experiences
Future Improvements
- GAN-based QR stylization
- Mobile app with real-time camera analysis
- Integration with QR generation libraries for automated output
Hackathon Submission Requirements
- Project Code Repository: Include GitHub/Colab link with instructions.
- Demonstration Video: <3 minutes, showing project workflow.
- OSS/Apache License recommended.
- Text Description: Provided in this README.
- AI Model Use: KMeans + AI prompt generation.

AI-Assisted AesthetiQR ensures visually pleasing, functional, and context-aware QR codes for designers, marketers, and artists.
