# Udemy Transcript Downloader

A NodeJS-based tool for downloading transcripts from Udemy courses. This script uses Puppeteer to navigate through Udemy's UI and extract transcripts for each lecture in a course.

## Features

- Downloads transcripts from any Udemy course you have access to
- Creates individual transcript files for each lecture
- Generates a combined transcript file with all lectures
- Optionally downloads `.srt` files with timestamps for each lecture
- Scrapes and saves course content structure
- Supports email + password authentication
- Handles Cloudflare security challenges
- Runs in headless mode for better performance

## Prerequisites

- Node.js (v14 or newer)
- NPM
- A Udemy account with access to the course you want to download transcripts from

## Installation

1. Clone this repository:
   ```
   git clone https://github.com/TOA-Anakin/udemy-transcript-downloader.git
   cd udemy-transcript-downloader
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Create a `.env` file in the root directory with your Udemy credentials:
   ```
   UDEMY_EMAIL=your-email@example.com
   UDEMY_PASSWORD=your-udemy-password
   ```

   > 💡 **¿Necesito guardar mi contraseña aquí?** Sí. El script inicia sesión en Udemy de forma automática, por lo que debe leer tu
   > correo y contraseña desde variables de entorno. El archivo `.env` no se comparte por defecto con Git (está incluido en `.gitignore`),
   > pero si compartes el proyecto manualmente asegúrate de excluirlo para no exponer tus credenciales. Si prefieres no almacenar tu
   > contraseña en texto plano, puedes crear el archivo justo antes de ejecutar el script y eliminarlo después de usarlo.

## Usage

Run the script with the URL of the Udemy course as an argument:

```
npm start "https://www.udemy.com/course/your-course-url/"
```

Or use the direct Node.js command:

```
node src/index.js "https://www.udemy.com/course/your-course-url/"
```

The script will:

1. Ask if you want to download `.srt` files (with timestamps) for each lecture
2. Ask how many tabs to use for downloading transcripts (default is 5)
   - A higher number can speed things up, but requires a good PC (enough CPU and RAM)
3. Open a headless browser and navigate to Udemy login
4. Submit your email, switch back to password login if Udemy shows the code screen, and fill in your password using the values from the `.env` file
5. Navigate to the course page
6. Scrape course content structure
7. Enter the course player
8. Go through each lecture and download available transcripts
9. Save individual transcript files in the `output` directory

## Output Files

All output files are saved to the `output` directory:

- `CONTENTS.txt` - Course structure with sections and lectures
- `[Lecture Name].txt` - Individual transcript files for each lecture
- `[Lecture Name].srt` - Individual transcript files with timestamps in SubRip format (optional)

## Troubleshooting

- **Login Issues**: Double-check that the email and password in your `.env` file are correct. Udemy may prompt for additional verification if it detects unusual activity.
- **Browser Crashing**: If you experience issues with headless mode, you can modify the script to use `headless: false` for debugging
- **Missing Transcripts**: Not all lectures may have transcripts. The script will create empty files for lectures without transcripts.
- **SRT Errors**: If `.srt` generation fails for a lecture, try increasing timeouts or re-running the script with fewer browser tabs open.
- **Slow Transcript Downloads**: The script can download transcripts in parallel using multiple browser tabs. If your PC is slow or has limited memory, stick to a lower number of tabs (e.g. 1–3). If you have a powerful machine, you can safely use 5 or more tabs for faster processing.

## License

MIT

## Disclaimer

This tool is for personal use only. Please respect Udemy's terms of service.
