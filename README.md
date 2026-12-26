# Byte Night: Local Tech Meetup

Flyer and design files for **Byte Night**, a free, beginner-friendly tech meetup I am organizing in Sault Ste. Marie, Michigan ("the Soo"). It is planned to start in spring 2027, on a Monday from 6 to 8 PM, and then meet every second Monday of the month.

**Status:** Planning. The spring flyer is the current version.

Organized by David W. Rich, Retired U.S. Air Force Master Sergeant.

<p><img src="docs/images/byte-night-flyer.svg" alt="Byte Night spring flyer" width="480"></p>

## About the meetup

- Open to anyone interested in tech, at any skill level, including students from Lake Superior State University and Bay Mills Community College.
- Topics include computers and PC builds, Raspberry Pi and cyberdecks, coding, 3D printing, cybersecurity, gaming PCs, ham radio, mesh and LoRa, and AI.
- People can bring a project for a short show-and-tell, or just come to meet other tech people and pick up ideas.
- Goals include helping younger people in the Upper Peninsula find mentors and paths into tech careers, and helping seniors get comfortable with new technology.

## Why I started it

I wanted a regular, friendly place in the Soo where people who are curious about tech can meet, learn from each other, and get help, modeled on community tech meetups I have seen elsewhere.

## Files

| File | What it is |
|---|---|
| `flyer/byte-night-flyer-spring.pdf.b64` | Current spring 2027 flyer (PDF, stored as base64; see below) |
| `flyer/preview-1.png.b64` | Preview image of the spring flyer |
| [`flyer/flyer-spring.html`](flyer/flyer-spring.html) | HTML/CSS source the flyer was rendered from |
| `flyer/tech-meetup-flyer-earlier-draft.pdf.b64`, `flyer/tech-meetup-flyer-earlier-draft.png.b64` | Earlier draft that showed a January 11, 2027 start, before the move to spring |

## Skills shown

- Community event planning and outreach
- Flyer design with HTML and CSS
- Clear, welcoming copy for a mixed audience

## Opening the PDF and image files

The GitHub upload tool accepts text only, so the PDF and PNG files are stored as base64 text with a `.b64` ending. To get the original files back, run this once after downloading the repository:

```bash
python3 scripts/restore-binary-assets.py
```
