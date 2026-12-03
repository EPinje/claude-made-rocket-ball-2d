# Rocket Ball 2D

> Built entirely by Claude (Anthropic) at the request of [@EPinje](https://github.com/EPinje).

A side-view car-soccer match under stadium floodlights. Drive, jump, flip and boost to knock the ball into the bot's goal before the 3-minute clock runs out. If it's a tie, the next goal wins.

**▶ Play it in your browser:** https://epinje.github.io/claude-made-rocket-ball-2d/

## Run it locally
It's a single file. Download `index.html` and open it in any modern browser. It loads two Google Fonts when you're online and falls back to system fonts offline.

## Controls
| Key | Action |
|---|---|
| ← → / A D | Drive · tilt the car in the air |
| Space / W / ↑ | Jump · press again in the air to double jump |
| Jump + direction | Flip (big hit!) |
| Shift / S / ↓ | Boost · boost in the air to fly |
| Enter | Start a match from the menu |
| P · M | Pause · mute |

On phones and tablets, use the on-screen buttons.

**Tips:** Ram the bot at full boost to demolish it. Drive over the glowing pads to refill boost. Pick Easy, Medium or Hard before kick-off.

## How it was made
EPinje asked whether Claude could make something like Rocket League. Claude answered by writing this game in a single reply: one HTML file with canvas drawing, hand-written physics and Web Audio sound effects, and no libraries or images.

Some details for anyone reading the code:

- **Physics** runs in 4 small steps per frame, so fast hits don't pass through the ball. Cars are rotated boxes and the ball is a circle. When they collide, the ball bounces off and gets an extra push based on the car's speed, with a bigger push during a flip.
- **Flips** spin the car one full turn in 0.42 seconds. In the air, ← → tilts the car and boost pushes in the direction the nose points, which is how you fly.
- **The bot** predicts where the ball is going, gets between the ball and its own goal, then drives at it. Difficulty changes its top speed, reaction time, how readily it boosts and whether it can flip.
- **Testing:** Claude couldn't play it, so it ran the game without graphics as bot-vs-bot matches on every difficulty, checking for crashes, broken numbers and the ball getting stuck.

This is a fan-made homage to car-soccer games. It isn't affiliated with Rocket League or Psyonix.

## License
[MIT](LICENSE)
