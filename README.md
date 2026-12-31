# Vista

An interactive 3D concert preview app for desktop and mobile browsers.

**Which ticket would you buy if the seller only told you the row?** In this fictional concert, moving four seats changes whether you can see the singer.

![Two views of the same stage. A speaker tower sits to the right of the singer from seat 4 and blocks the singer from seat 8.](docs/sightlines.jpg)

**[Interactive guide](docs/Vista.html)** · [Build plan](#build-plan) · [Pilot](#pilot) · [Kickoff](#kickoff) · [Original spec](Specs/Vista.md)

> **Status · Design proposal**  
> The guide contains a working perspective illustration, a 15-task checklist and a kickoff worksheet. The full 3D app and real venue validation are planned.  
> Open [docs/Vista.html](docs/Vista.html) on GitHub, choose **Download raw file**, then open it in a browser. No installation, server or account is required.

## Try it in a minute

1. Select **Side H, seat 4** and then **seat 8**. Both cost $125 in this example.
2. Toggle the speaker tower to see how the production changes the same seat.
3. Switch to **Center P, $95**. Would you pay $30 extra if the closer ticket could place you anywhere in row H?

<details>
<summary><strong>Why four seats change the answer</strong></summary>

The singer is at the origin in the floor plan. At 5.2 m from the stage, a tower spans 1.44–2.40 m to the right of center. Both seats are in a row 13 m from the stage.

| Seat | Lateral position | Sightline at the tower | Result |
| --- | ---: | ---: | --- |
| H4 | 2.1 m | 2.1 × 5.2 / 13 = 0.84 m | Clear |
| H8 | 4.5 m | 4.5 × 5.2 / 13 = 1.80 m | Blocked |

The model checks a single target at center stage with a tower tall enough to block it. Four of the twelve seats in H are affected. The seller’s assignment policy and available inventory are unknown, so this count cannot tell us the odds of getting one of them.

</details>

## Build plan

Keep the preview free to use across ticket sellers. Start with one concert venue and a single decision a fan can make in it.

| Phase | Deliverable | How we decide to move on |
| --- | --- | --- |
| 01 · Sightlines | Python seat generator and a minimal Three.js viewer | The view and the ray test agree on H4 and H8, with and without the tower. |
| 02 · Comparison | Search, labeled zones, seat POV and two tickets at the same zoom | A fan compares a known seat with an unknown seat in a row on their phone. |
| 03 · Real room | A measured venue and one event layout | Check eight withheld photos and investigate every missed obstruction. |
| 04 · Buyer test | Five sessions, a textured version and a device performance log | At least four buyers spot the obstruction unaided and nobody takes an estimate as a guarantee. |
| 05 · Repeatability | A second venue built from the same file format | The viewer needs no venue-specific edits. Record time and cost by step. |

These are proposed tests. No pilot results or venue partnerships are implied.

<details>
<summary><strong>How a concert becomes a preview</strong></summary>

```mermaid
flowchart TD
    V["Venue measurements"] --> B["Python build"]
    S["Show layout"] --> B
    B --> G["Geometry and seat IDs"]
    B --> R["Visibility by target"]
    G --> T["Three.js viewer"]
    R --> T
    T --> A{"Seat known?"}
    A -->|Yes| E["Seat view"]
    A -->|No| W["Range of row views"]
    E --> C["Compare tickets"]
    W --> C
```

- **Venue files** hold floor elevations, printed seat labels, accessible spaces, rails and section boundaries.
- **Show files** place the stage, screens, towers and closed seats. A changed layout invalidates previous visibility calculations.
- **Python** validates the inputs and exports the scene, seat index and sightlines. Keep each feature’s calculations, UI and tests together.
- **TypeScript** handles picking, camera motion and comparison. Instance repeated chairs, simplify distant geometry and draw on demand. Test slow frames on real devices.

</details>

<details>
<summary><strong>What follows the first preview?</strong></summary>

Add tap-to-jump, nearby amenities and local bookmarks once seat selection works. Introduce discovery filters as venues are added. Keep accounts, ratings and saved event histories for a later backend. Try photorealistic materials on the measured room before investing in photo-based reconstruction.

</details>

## Pilot

[Miller Theatre at Columbia](https://www.millertheatre.com/about/venue-booking) is a candidate. Ask for access and permission to capture reference photos. Its stage plan is a starting point. Seat coordinates and row elevations still need verification.

1. Choose 24 seats across the room, including edges, the balcony and rails. Record the lens, eye height and exact position.
2. Fit the model with 16 seats. Set eight aside before calibration and compare projected landmarks with those photos.
3. Run five buyer sessions comparing a seat chart with Vista. Alternate which comes first. Record mistakes, time and whether buyers understood the limitations.

<details>
<summary><strong>What do we need to learn from existing products?</strong></summary>

[SeatGeek](https://support.seatgeek.com/hc/en-us/articles/360007200074-What-are-the-seat-numbers-for-my-tickets) explains why a buyer can have a row without seat numbers. [FromRow](https://fromrow.com/) and [Seat Viewpoint](https://seatvp.com/) already advertise interactive concert views. Test whether buyers can identify the downside of a row-only offer faster with Vista.

Start with manually entered prices. [Ticketmaster Discovery](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/) documents event data, price ranges and static maps. Its [Partner API](https://developer.ticketmaster.com/products-and-docs/apis/partner/) is restricted. Keep live inventory outside the initial scope.

</details>

## Kickoff

- **5 minutes** — Choose the first concert layout and a real hall to approach.
- **10 minutes** — Agree on the two test seats, coordinate system and what counts as a blocked view.
- **5 minutes** — Pick leads for geometry and browser interaction. Set the first demo date.

Use **Kickoff** in the guide to record choices. Checkmarks and notes stay local to the browser. Download the Markdown plan to share it or paste it into a GitHub issue.
