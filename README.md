# Dingleben

A 2D ragdoll boxing game for one player against a computer opponent. Download or clone this repository and open `index.html` in a browser. Select **Start bout**. The game runs offline with no installation or dependencies.

| Control | Action |
| --- | --- |
| A / D or arrow keys | Move left / right |
| J | Quick punch |
| K | Power punch |
| Space (hold) | Guard |
| Esc | Pause or resume |
| R | Restart |

On a touchscreen, use the buttons below the ring. Hold movement and guard as needed, and tap to punch.

A bout lasts two minutes. Deplete the opponent's condition or fill their concussion meter to win by knockout. If both fighters remain standing at the bell, accumulated damage determines the decision.

- **Concussion** increases sway, stun and punch recovery time.
- **Body damage** slows movement and stamina recovery.
- **Arm fatigue** reduces punch damage and gradually recovers. Guarding reduces incoming damage but costs stamina and adds fatigue.

Each fighter uses linked joints, spring-driven poses, gravity and floor constraints. Punches register when a moving glove overlaps the opponent during the active part of the swing. A knockout disables the pose springs so the fighter collapses under gravity. Damage values are fictional game mechanics.
