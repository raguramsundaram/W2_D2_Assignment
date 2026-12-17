# Week 2 Day 2 - JSON Prompting for Tamil Visuals

## Social Eagle - Gen AI Architect Program

### Project: A Pongal Celebration in Kongu Nadu

## Objective

Create a reusable JSON prompt to generate culturally
authentic Tamil images and a short cinematic video.

## Tools Used

- Visual Studio Code
- ChatGPT Image Generation
- Google Flow
- Python JSON Validator
- GitHub Desktop

## Cultural Context

- Region: Erode, Kongu Nadu, Tamil Nadu
- Period: January 2026
- Festival: Thai Pongal
- Textile: Maroon handloom cotton saree
- Architecture: Traditional tiled-roof village house

## Image 1 - Base Image

![Base Image](01_Base_Image.webp)

Original JSON template with early morning lighting
and wide camera framing.

## Image 2 - Golden Hour

![Golden Hour](02_Golden_Hour.webp)

Field changed: setting.time_of_day

Early morning was changed to Evening golden hour.

Result: Warmer sunlight and golden tones.
Some background and subject positions also changed.

## Image 3 - Close-up

![Close-up](03_Close_Up.webp)

Field changed: camera.shot

Wide shot was changed to Close-up shot.

Result: Tighter framing of the woman and Pongal pot.
Golden-hour lighting was maintained.

## Video - Cinematic Push-in

[Watch Video](04_Cinematic_Push_In.mp4)

Added a motion block to the existing JSON template.

- Subject motion: Gentle stirring and soft smile
- Environment motion: Steam and flickering fire
- Camera motion: Slow cinematic push-in
- Duration: 5 seconds

## Validation

Validated JSON syntax using:

python3 -m json.tool tamil_prompt.json

Compared all generated images and checked
lighting, framing, cultural details and motion.

## Challenges and Limitations

Changing a single JSON field produced the intended
visual change, but also caused minor variations
in character appearance and background composition.

JSON prompting improves control but does not
guarantee complete visual consistency.

## Key Learnings

- JSON Prompting
- Structured Prompt Engineering
- Controlled Field Modification
- Cultural Authenticity
- Image-to-Video Generation
- Camera Motion Control
- Output Validation

## Author

Raguram
Founder - Film Wedding Days
Social Eagle Gen AI Architect Student
