# ZIN REMOTION AI STUDIO

Starter Remotion Shorts project. It creates a 30-second 1080x1920 video from editable text props.

## Important
- Android/Termux is used to edit and upload the source.
- GitHub Actions performs rendering on Ubuntu; Android Termux is not a supported native Remotion rendering environment.
- GitHub Actions usage is quota-limited. This is not unlimited cloud rendering.
- This starter uses procedural graphics, not generated historical footage or fact-checking.
- Replace the sample scene copy with verified historical content before publishing.

## Local project setup
Install Termux packages:
`pkg update && pkg upgrade -y && pkg install nodejs-lts git -y`

In the project folder:
`npm install`

Do not run `npm run render` in Termux expecting it to work; render in GitHub Actions.

## GitHub phone workflow
1. Create a new public GitHub repository named `zin-remotion-ai-studio`.
2. Upload all files and folders from this ZIP to the repository root.
3. Open Actions > Render ZIN Shorts > Run workflow.
4. Enter title, subtitle, and a short narration.
5. Wait for the workflow to finish.
6. Open the completed run, download the `zin-remotion-video` artifact, and extract the MP4 on your phone.

## Edit the visual scenes
Edit `src/Video.tsx`. The six sample scenes are in the `scenes` array.
