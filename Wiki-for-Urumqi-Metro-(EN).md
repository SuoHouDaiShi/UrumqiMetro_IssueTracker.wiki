# Urumqi Metro Player Guide

> [中文版](https://github.com/SuoHouDaiShi/UrumqiMetro_IssueTracker/wiki/%E4%B9%8C%E9%B2%81%E6%9C%A8%E9%BD%90%E5%9C%B0%E9%93%81%E7%BB%B4%E5%9F%BA)

> [!CAUTION]
> The English version was translated by AI, may not be 100% accurate from the Chinese version.

Applies to version **1.0.0-release**. Passengers can start from "Ticketing & Top-up", while station builders can start from preparing the MTR station area and placing equipment. The technical index lists item IDs, sign identifiers, and save data that can be used for map maintenance. Monetary amounts in this document default to in-game calculation units.

- [Version & Basic Operations](#version--basic-operations)
- [Ticketing & Top-up](#ticketing--top-up)
- [Fares & Settlement](#fares--settlement)
- [Station Building & Device Operation](#station-building--device-operation)
- [Station Information Board](#station-information-board)
- [Language & Layout](#language--layout)
- [Complete Item & Wayfinding Index](#complete-item--wayfinding-index)
- [Technical Information & Save Data](#technical-information--save-data)
- [Troubleshooting](#troubleshooting)

## Version & Basic Operations

The three numbers in `1.0.0-release` represent the mod generation, the version within that generation, and the patch number for that version. This is the initial version and initial patch of the first-generation mod.

| Channel | Meaning |
| --- | --- |
| `release` | Official release |
| `rc` | Release candidate; major features are close to release, with details still being polished |
| `beta` | Beta build; more stable than `insider` |
| `insider` | For early access to work-in-progress content |

| Item | release |
| --- | --- |
| Chinese & English Name | 乌鲁木齐地铁 · Urumqi Metro |
| Mod ID | `umtr` |
| Author | `TWSFTS_07007` |
| Platform | Minecraft Java Edition 1.20.1, Java 17+ |
| Forge | Declared range 47.4.1 (inclusive) to 48 (exclusive); verified on 47.4.1 |
| Dependencies | MTR 4.0.5, required on both client and server |
| Localization | `zh_cn`, `zh_hk`, `lzh`, `en_us` |
| Creative Mode | "Urumqi Metro" tab, 33 directly selectable items. Single-journey tickets are issued by ticket machines. |

The **brush** mentioned in this document refers to the MTR brush. Brush Shift+Right-Click means holding the sneak key while interacting; the default sneak key is Shift. Configuring devices requires permission to modify the corresponding block. Items with special operation instructions can show details when Shift is held in the inventory. All 34 registered items always display their mod attribution.

## Ticketing & Top-up

### From Purchase to Exit

1. Right-click an operating "Ticket Machine (Urumqi)". The machine uses the MTR station area it is located in as the origin station.
2. On the "Buy Single-Journey Ticket" page, click a station on the network map, or select a station name from the line directory below. Scroll the mouse over the map to zoom at the cursor position, from the initial size up to 8×. After zooming in, hold the middle mouse button to drag. Scrolling outside the map browses the station directory.
3. Verify the origin, destination, and fare, then choose to pay with iron ingots, diamonds, or MTR balance. After purchase, the ticket enters your inventory. If removing the payment items frees up an entire slot, the ticket can still be issued normally.
4. Hold the ticket in your main hand or off hand, approach the entry gate from the passage direction, and pass through once it opens. Use the same ticket at the exit gate of the destination station on the ticket. After a successful exit, the single-journey ticket is reclaimed.

Gates prioritize the ticket card in the main hand, and check the off hand when the main hand holds no card. Minerals such as iron ingots are used to pay at ticket machines; passing through gates requires a ticket card. If you enter by paying with a ticket and then switch to another card, the journey cannot be settled normally.

### Single-Journey Ticket Usage Example

After selecting Station B at Station A, the ticket machine issues a ticket for this journey. Use this ticket to enter the gate at Station A and exit at Station B. If you mistakenly arrive at Station C, the ticket's destination does not match the exit station, so you should return to Station B to complete the journey. Before entering, check whether you are holding the single-journey ticket purchased for this journey, especially when both main hand and off hand hold ticket cards. Ticketing and validation use the network and stations of the current dimension; ticket data is issued by the server.

### Obtaining Transit Cards

The lower half of the Urumqi ticket machine is a villager workstation. You can obtain the following cards through the ticket clerk's novice trades.

| Trade | Required Items |
| --- | --- |
| Hongshan Card | 10 iron ingots |
| Octopus | 1 Hongshan Card and 1 vanilla MTR ticket machine |

### Top-up

Open the ticket machine's "Transit Card Top-up", then select the amount, the card in your inventory or off hand, and the payment method in order. Custom amounts range from **¥0.10 to ¥10,000.00**, with up to two decimal places. Octopus top-up amounts must be **integer multiples of ¥0.80**. After paying, wait for the interface to confirm and check the balance. Stay within about 6 blocks of the machine during the operation. Ticketing sessions are valid for about 5 minutes; reopen the interface after expiry.

| Payment Method | In-game Conversion | Applicable Scenarios |
| --- | --- | --- |
| Iron Ingot | 1 = ¥1.00 | Single-journey tickets, Hongshan Card top-up, Octopus top-up |
| Diamond | 1 = ¥10.00 | Single-journey tickets, Hongshan Card top-up, Octopus top-up |
| MTR Balance | 1 point = ¥0.80 | Single-journey tickets, Hongshan Card top-up |
| Emerald | 10 = 1 Octopus balance point, converted to HK$1 in the interface | Octopus top-up |

Payment units are rounded up. For a ¥5 single-journey ticket, the three payment methods consume 5 iron ingots, 1 diamond, or 7 MTR balance points respectively. Topping up ¥8 with diamonds deducts 1 diamond, and the credited amount is still ¥8.

### Station Names in the Ticketing Interface

The ticketing interface follows the Minecraft language. Simplified Chinese, Traditional Chinese (Hong Kong), and Classical Chinese use the Chinese station names entered in MTR; the English interface prioritizes English, and journey details may include Chinese, e.g., **Destination Balou (八楼)**. When space is insufficient, Chinese may be moved to a new line with a smaller font size. Map selection and hover labels only take the current language's name; if that language name is missing, it is left blank. Station builders can complete station names in the MTR dashboard.

## Fares & Settlement

### How Routes Are Calculated

MTR's public routes form bidirectional fare segments between adjacent stopping stations, with loop lines connecting head to tail. Transfer station areas set as interconnected are grouped into the same station group. Services with the same transport mode and route number are grouped into the same line. When the number is missing, grouping is by transport mode and line color. A station group served by at least two different lines is recognized as a transfer station.

Fares first take the path with the **fewest segments**, then among equal segment counts take the path with the **fewest transfers**. Track length, in-game distance, and the actual train ridden by the player are not included in the formula. If the network is unreachable, the ticket machine issues no ticket, and the machine's own station cannot be used as a single-journey ticket destination. When both origin and destination are ordinary stations, the ordinary fare table applies, even if lines were changed en route.

### Ordinary Station to Ordinary Station

The ordinary station tiered fare references the segmented pricing approach of the real Urumqi Metro. The real Line 1 is about **27.6 km** long, has **21 stations**, and a full ordinary single-journey ticket costs **¥7**. Real pricing is distance-based, starting at ¥2 for 5 km. In-game, if 21 stations are arranged consecutively, the two ends are 20 stopping segments apart, and both ends are recognized as ordinary stations by the fare system, then it falls into the **18–21 segment ¥7** tier. When an endpoint is recognized as a transfer station, the formula in the next section applies. [Urumqi Urban Rail Group Fare Information](https://www.urumqimtr.com/pwxx) · [Urumqi Municipal Government Line 1 Length and Station Count](https://www.wlmq.gov.cn/wlmqs/c119251/202303/8d11c181750943fea54039b60690f55d.shtml)

| Segment Count | Standard Fare |
| --- | ---: |
| 0–4 | ¥2.00 |
| 5–7 | ¥3.00 |
| 8–10 | ¥4.00 |
| 11–13 | ¥5.00 |
| 14–17 | ¥6.00 |
| 18–21 | ¥7.00 |
| 22–27 | ¥8.00 |
| 28–33 | ¥9.00 |
| 34–39 | ¥10.00 |
| 40+ | From ¥11.00, +¥1.00 for every additional full 6 segments |

### At Least One End Is a Transfer Station

Calculated as **¥2.00 + ¥0.30 × segment count + ¥0.50 × transfer count**, rounded to the nearest whole yuan, with a minimum of ¥2.00 and a maximum of ¥10.00. Zero segments are counted as ¥2.00. Ordinary station tiered fares continue to increase with segments.

| Journey | Standard Fare | Hongshan Card | Octopus Settled via Urumqi Network |
| --- | ---: | ---: | ---: |
| Both ends ordinary, 5 segments | ¥3.00 | ¥2.70 | 4 points |
| Transfer-station endpoint, 5 segments, 1 transfer | ¥4.00 | ¥3.60 | 5 points |
| Transfer-station endpoint, 20 segments, 4 transfers | ¥10.00 | ¥9.00 | 13 points |
| Both ends ordinary, 40 segments | ¥11.00 | ¥9.90 | 14 points |

### Comparing Two Fare Types on the Same Line

Assume A to F are exactly 5 stopping segments apart. If both A and F are ordinary stations, the fare is ¥3.00. If F is also served by two lines, then A to F is calculated as ¥2.00 + 5 × ¥0.30 = ¥4.00 after rounding, even if you always ride the same line with zero transfers en route. Conversely, when both ends are ordinary stations, even if the route passes through transfer stations or involves transfer actions, the ordinary station tiered table still applies. Use this case to verify the reason for fare changes after adding new lines.

### Differences Between the Three Ticket Cards

| Ticket Card | Entry | Exit |
| --- | --- | --- |
| Single-Journey Ticket | Validates the origin and dimension written by the ticket machine | Validates the ticket's destination and the same ticket; reclaimed on success, fare already paid at purchase |
| Hongshan Card | Card balance at least ¥1.80 | Deducts 90% of the standard fare from the card balance. Refuses passage and retains the journey when balance is insufficient |
| Octopus | Urumqi gates require at least 3 MTR balance points, writes the MTR entry zone | Uses the player's MTR balance; settlement rules depend on the entry/exit gates |

The Octopus balance belongs to the player's account. Swapping to another Octopus item still accesses that player's MTR balance. If entry and exit are completed by Urumqi gates in the same dimension, the exit settles by dividing the standard fare by ¥0.80 and rounding up to balance points. If the vanilla MTR entry gate is used, or only legacy zone records exist, the Urumqi exit gate settles as **2 points + the sum of the absolute differences of the three zone values**. Journeys processed by the vanilla MTR exit gate settle by vanilla MTR mechanics.

## Station Building & Device Operation

### Prepare MTR Data First

In the railway dashboard, define station areas, set platforms, route numbers, line colors, public stopping tables, and entrances/exits. Separate languages in station names and line names with the half-width vertical bar `|`. Below are inputs you can use directly as reference.

```text
Station Name    八楼|بالۇ|Balou
Route Name      1号线|1-لىنىيە|Line 1
Exit Number     B2
Exit Destination 高铁南广场|جەنۇبىي مەيدان|South Railway Station Square
```

Test ordinary stations, transfer-station endpoints, and disconnected stations in sequence with the ticket machine. After changing lines, reopen any open ticketing interface to get new quotes. PIDS, route maps, and direction wayfinding also require selecting the corresponding platform or line.

### From MTR Data to In-Station Display

| Target | Required Data | Common Check Location |
| --- | --- | --- |
| Ticket machines, gates, station name signs | Valid MTR station area where the device is located | Station areas and platform assignments in the railway dashboard |
| PIDS, lintels, route maps | Corresponding platform, public routes, and actual stopping order | Platform selection, route editing, train direction |
| Entrance hanging signs and MTR entrance identifiers | Station entrance numbers and destinations | MTR station entrance list |
| Station information board | The MTR station area it is located in and surroundings data edited in-game | Verify the station area first, then open the board editor |

When a station has two directions, first verify platforms and termini in MTR separately, then bind devices for both waiting directions. After changing lines, check the ticket machine, platform lintels, and PIDS once each to confirm quotes, directions, and arrival data respectively.

### Ticketing Facilities

You can first build a complete, direction-clear boarding path in the concourse. Place a ticket machine, entry gates, waiting area, exit gates at another station, then run a full trip with a valid single-journey ticket. For rows of gates, verify passage direction first, then bind the overhead signs. When binding, if the target has multiple gates, click each gate body and toggle the mode once to confirm the sign updates the correct passage.

| Device | Placement & Operation |
| --- | --- |
| Ticket Machine | Place within the corresponding MTR station area, reserving two blocks of height. Normal right-click opens the ticketing interface. Brush Shift+Right-Click toggles between operating and disabled. When disabled, the body displays a notice. |
| Gate | Place side by side in the same direction, leaving one block above the body. When closed, anti-jump collision is two blocks high; when open, the passage is released. Brush right-click selects "Entry", "Exit", or "Maintenance Disabled". Brush Shift+Right-Click toggles between the standard body and the filler piece used for edge capping. |
| Gate Indicator Sign | Brush right-click the sign, then brush right-click the target gate to bind. The face displays direction or disabled notice according to gate state. Brush Shift+Right-Click the sign to clear the binding. |
| Gate Indicator Sign Pole | Place on the pole interface of the corresponding sign. |

### PIDS & Route Maps

| Device | Placement & Operation |
| --- | --- |
| Passenger Information Display, Line 1 style | Reserve two blocks horizontally. Brush right-click either half, and select a platform in the menu. Brush Shift+Right-Click toggles the info bar between left and right positions, with all elements keeping the same size. The Chinese terminus title is "本次列车终点站" (This train terminates at). |
| Passenger Information Display, Line 2 style | Also occupies two blocks. The color card is composed of the actual arriving train's line name, number, and line color. Available languages appear together on the color card, and ads display proportionally. |
| Passenger Information Display Pole | Connect a straight pole segment to the interface above the display; existing poles can be extended upward. |
| Route Map (Urumqi) | Place on a wall, reserving one block wide and two blocks high. Brush right-click selects a platform; brush Shift+Right-Click either half to switch direction. Displays this station, subsequent stations, terminus, and transfer info according to the selected platform and direction. |

The PIDS line name refers to the device style; data comes from the selected platform's train operation info. Each screen takes up to two trains by estimated arrival time, omitting platform numbers. When time reaches one minute, only minutes are shown; when over 20 seconds but under one minute, only seconds are shown; in the last 20 seconds, "即将进站" (Arriving) is shown; after arrival, "列车已进站" (Arrived) is shown. When there is no arrival data, the corresponding info is left blank, while the clock, ads, and prompts continue to display. The clock shows hours and minutes in game time. The carousel has four real photos (People's Park, Xinjiang International Grand Bazaar, Hongshan, Urumqi Station) and five promotional frames drawn to the ad area's proportions (Urumqi Metro, civilized boarding, green travel, platform safety, door-closing warning). The yellow-background door-closing warning poster reads "灯闪铃响，止步等候" (Lights flash, bell rings — stop and wait), with a red circle pattern showing a closing door and a no-rushing mark. At the bottom, three sets of scrolling messages rotate: safe waiting, welcome aboard, and the supervision service phone number. Countdowns, statuses, termini, game clock, and Chinese/English/numbers in ad slogans for the current and next trains use bold. Info titles and Uyghur letters use regular weight.

| Time to Estimated Arrival | Chinese Example | English Example |
| --- | --- | --- |
| At least 1 minute | 3 分钟 | 3 min |
| Over 20 seconds and under 1 minute | 35 秒 | 35 s |
| Within 20 seconds remaining, not yet arrived | 即将进站 | Arriving |
| Arrived and service still valid | 列车已进站 | Arrived |

### Platforms, Screen Doors & Station Signs

| Device | Placement & Operation |
| --- | --- |
| Platform Block (full, indented) | Both styles have a salt-and-pepper patterned stone top. The indented style is recessed along the track side to create the platform edge. When placed directly below a compatible sliding screen door, it displays boarding and alighting markings, and can also recognize the vanilla MTR sliding door base class. The floor sticker extension layout is designed to Urumqi screen door dimensions and can cover adjacent ground. When only one platform block meets the conditions, the single-block scheme is used. |
| Sliding Screen Door | Available in Line 1 and Line 2 styles. Double-leaf doors reserve two blocks wide and three blocks high, with opening/closing following MTR platform door mechanics. The door leaf waistline moves with the glass. Use the brush to toggle between normal and isolated states; the indicator lights red when isolated. A buzzer sounds during normal opening/closing. Glass warning stickers on terminal platforms display according to platform nature, while the lintel can continue to select other info. |
| Fixed Glass, End Glass, and Lintel | Use the same fixed glass to assemble the door row; end glass can be used for corner capping. Brush right-click the lintel to change direction; brush Shift+Right-Click to change info display order. The lintel is generated following the door's position and style. |
| Wall-Mounted Station Name Sign | Choose Line 1 or Line 2 style, reserving two blocks horizontally. The station name is taken from the current station area. Brush right-click selects direction, or auto/terminal station. |
| Entrance Hanging Sign | Two styles can be wall-mounted or hung; same style and same orientation can be joined. Brush right-click selects an MTR entrance; the face displays station name, exit, and line color card. For numbers like `B2`, the letter is enlarged and the number is aligned to the letter's baseline as a smaller subscript. The Line 2 style can still be cycled with brush Shift+Right-Click. |

### Verifying Lintels, Door Bodies & Station Name Signs

1. Choose the line style, place sliding doors and fixed glass continuously along the platform, and cap both ends with end glass. After assembly, confirm the door, lintel, and platform floor stickers face the waiting side.
2. Use the brush to right-click the lintel, and check that the arrows, next station, and terminus match the actual direction. Shift+Right-Click to check the display content rotation. Station name, bound direction, next station, and route map appear according to the component and lintel style.
3. Open and close the doors once with an actual train, checking that the warning waistline moves with the door leaf and the buzzer triggers with opening/closing. Check the red indicator after isolation. Terminal platforms can be identified by the glass warning sticker.
4. In the inventory, the sliding door, fixed glass, and end glass always display "门" (Door), "玻璃" (Glass), and "玻璃尾部" (Glass End) respectively. Holding Shift on fixed glass expands the lintel brush instructions. A single mod attribution is kept in each item's tooltip.
5. Blue and yellow wall-mounted station name signs use the brush to select direction or terminal state. Lintels and both station name sign styles arrange English and Uyghur with unified primary/secondary font sizes: the main station name is the large tier, while "next station" and similar info are the small tier. When space is insufficient, both translations scale down proportionally. Both entrance hanging signs use DengXian bold for Chinese and English.

### Transfer Stickers, Outdoor Wayfinding & Furniture

| Device | Usage |
| --- | --- |
| Large/Small Transfer Wall Stickers | Pure yellow background, applied to a supported wall. Brush right-click selects the line; brush Shift+Right-Click toggles arrow direction. The diagonal-up arrow pairs with an up-stairs note and is placed above the text. The diagonal-down arrow pairs with a down-stairs note and is placed below the text. |
| Two Airport Express Wall Stickers | Blue background, about 1.4 blocks wide and 0.8 blocks high, with fixed destinations. Brush Shift+Right-Click changes the arrow; the standard style toggles between two directions, and the diagonal style cycles clockwise through four diagonals. |
| Transfer Floor Sticker | Place on the ground surface. Same-orientation pieces connected end to end extend the strip, and the entire strip displays the text once, centered. Brush right-click any piece in a continuous strip to select the transfer line. |
| Street Direction Sign & Pole | The sign body is double-sided, with the station name centered. Brush right-click selects a station with line service within 350 blocks. Brush Shift+Right-Click the face or support pole to toggle between the Urumqi Metro logo and the line-color train icon. The pole connects to the reserved space in the center of the sign body. |
| No Staying Here | Monochrome thin sticker, 1.6 blocks wide and 1 block high; reserve the adjacent wall when placing. Wall stickers, floor stickers, and this warning sticker have no player-blocking collision. |
| Waiting Bench (Line 2) | Right-click to sit, sneak to stand up. The seat is about 1 block long, 0.8 blocks wide, and 0.5 blocks high, with color taken from the MTR station's theme color. Same-orientation benches joined together form longer benches. |
| Barricade (Urumqi) | About 1.5 blocks high, with a central metal plate displaying a sign on both sides. The 07007 easter egg may appear when placing. The Line 1 PIDS metro logo also has this easter egg; existing devices retain the logo selected at placement. |

### MTR Signs

1. Place a vanilla MTR sign and use the brush to open its editor.
2. In the identifier list, select items with the Urumqi Metro logo preview. Entrances take destinations from the station's exit data; "Boarding" takes the line color from the selected line; "Bound" takes the selected direction and its terminus. The Chinese-on-top "Bound" style shows "终点站" (Terminus) when a terminal platform is selected, omitting the train icon.
3. On the physical sign face, use brush Shift+Right-Click to toggle used Urumqi identifiers between "Chinese—Uyghur—English" and "Uyghur—Chinese—English". Both sides sync, and the selected platforms, lines, and entrances remain usable.

| Selector Identifier | Purpose & Selectable Data |
| --- | --- |
| 出 / EXIT | Used to mark the exit direction; text changes with the sign face's language order. |
| Entrance | Select an MTR entrance to display the number and destination. Numbers with digits use a smaller subscript. |
| Boarding | Select a line for icon coloring; two layouts place the icon on different sides of the text. |
| Bound | Select the corresponding platform to take the terminus by direction. The Uyghur-on-top style and the Chinese-on-top style use different train-entering-tunnel patterns. The Chinese-on-top style shows "终点站" (Terminus) when a terminal platform is selected. |
| High-Speed Rail, Ticket Vendor | Fixed trilingual text, each with icon-left and icon-right layouts. |
| Line Color Card | Select a line in the MTR menu to draw with the real line logo color. The two directions adjust the sign face layout; inside the color card, the large line number stays on the left and the line name on the right, with Uyghur properly typeset right-to-left. |

Wayfinding identifiers with rectangular borders use a consistent frame width. When sign face space is insufficient, text is compressed horizontally first. When toggling language order with the brush, existing line, platform, or entrance selections remain usable.

## Station Information Board

A newly placed board is about **5 blocks long, 0.4 blocks thick, and 3.8 blocks high**, with the support included in the total height. A continuous 5×4 block placement space is required. Both faces share the same data and can be toggled independently. Existing four-block-wide styles display according to the block state in the save. The board title comes from the MTR station area it is located in.

Multiple information boards in the same dimension and the same MTR station area share the district map, exit text and bus data, network source, and evacuation diagram data. Each board can independently set its own language order, and whether exits appear on the left, right, or hidden in the top and surroundings info columns. Front/back display toggles are also saved independently per board. After placing boards for the same station at different entrances, you can edit the station area map only once, then arrange directions for each board.

### Main Interface

- **Brush right-click** opens the main settings. **Brush Shift+Right-Click** only toggles the display state of the clicked face.
- Choose "Chinese—Uyghur—English" or "Uyghur—Chinese—English". The board's exit details are arranged in the selected language order, with English and Uyghur scaled down relative to Chinese.
- Use the left/right arrows in the main interface to browse exits. Letter numbers are sorted alphabetically, and numbers with the same letter are sorted numerically. You can specify "Surroundings Info Column" and "Top Exits" as left, right, or hidden for each exit. The top uses directional arrows and multilingual exit markers that switch with language order.
- "Add Surroundings Info" takes one entry per line. Multilingual content for the same entry is separated by the half-width `|`, with up to 12 lines per exit. Surrounding bus routes are optional. Info columns on the same side can include multiple exits side by side, with space automatically allocated by the board.
- The network map can be **Automatic Network** or **Urumqi Network**. Automatic mode draws from the current dimension's MTR data, arranges station names in the board's language order, and scales uniformly within the frame. The built-in network is a fixed map provided with the mod.
- The evacuation diagram can be **Ordinary Station**, **Transfer Station**, or **Image Host Link**. Links are HTTPS direct image links with valid domains `i.imgur.com`, `i.postimg.cc`, `images2.imgbox.com`, `s2.loli.net`, `s3.bmp.ovh`. Web share addresses should be converted to direct image links.

### District Map Editor

Click "Open Station District Map Editor" in the main interface to enter the second-level interface. Select elements on the left, draw and preview in the center, and manage added elements on the right. Both sides are categorized by **Metro Elements, Municipal Elements, Surrounding Buildings**.

| Element | Drawing & Editing |
| --- | --- |
| Station Body | Select the station rectangle, click two opposite corners, then submit. Select a placed station and enter editing, then Ctrl+Left-Click and drag a vertex to rotate. Exit connection points move with the station body. Names keep a readable orientation; when near vertical, Chinese can be arranged character by character. Only one station body is allowed per map. |
| Metro Line | Draw point by point, setting name and color. Hold Shift for horizontal or vertical alignment. Metro elements are placed above roads and buildings. |
| Roads and Elevated Roads | Main roads, secondary roads, curved segments, and elevated roads are all line tools. Draw point by point or align with Shift. Road names are prioritized at the middle of the road, avoiding corners. When the midpoint is covered by a station, it moves toward the side with more space first. Near-vertical roads use character-by-character layout along the line. |
| Lakes, Rivers | Default is a closed polygon drawn point by point, with at least three points. Holding Shift when placing the first point switches to defining a rectangle with two opposite corners. |
| Straight Exit, Bent Exit | The first point connects to the station edge, and the last point places the exit. Straight uses two points; bent uses at least three. Fill in a unique number and choose whether there is an elevator. Near existing entrance connection points, it snaps on the same edge line and maintains spacing; press Ctrl to temporarily cancel proximity snapping. |
| Surrounding Legends | Select hospital, residence, parking lot, bus stop, park, government agency, hotel/hostel/building, bank, school, mall, dining, or other, then click to place. Bus stops can change color and support silhouettes, rounded base plates, and square base plates. Icons use a transparent background or the selected base plate. Exits, metro stations, and elevators are expressed in the map body. Lakes are drawn as areas, and elevated roads use the road tool. |

Exit numbers accept a single Latin letter followed by up to three digits, e.g., `B2`, or a single Chinese character, e.g., "东" (East). Numeric suffixes are typeset by the exit subscript rule. The map only shows exit numbers and optional elevator icons; exit surrounding destinations are filled in the main interface's info column.

Right-click an existing element on the map to select it, or select it from the management list and then click the map to activate editing. Clicking outside the map does not enable geometry editing. Once activated, you can change names, colors, exit info, or drag nodes. Before deleting the station body, delete the exits connected to it first.

"Submit" applies the draft to the current map, "Save" saves and stays in the interface, and "Back" or exiting attempts to auto-save valid changes. It is recommended to submit after completing each element before continuing to edit others. Each board allows up to **48 elements**, and each line-type element allows up to **20 nodes**. Names are up to 72 characters, and each exit's surroundings info and bus text are up to 120 characters. If another player saves first, reopening the board loads the latest data.

### Differences Between Edit, Submit & Save

- **Selecting an element** locates it in the management column. Only after activating editing within the map range can you drag points, change shapes, or rotate. Exit destinations and bus text in the main page are independent of map geometry editing.
- **Submitting an element** merges the current drawing or modification into the board's draft. Submit after drawing each element, then select the next. Existing elements re-enter editing from the management list or the canvas.
- **Save** writes submitted content back to the board. Exiting attempts to auto-save valid modifications. When multiple players edit the same station's shared data simultaneously, if a version conflict occurs, reopen the interface and compare with the just-saved content before re-entering.
- **Check both faces and another board at the same station separately**. Brush Shift+Right-Click acts on the clicked face. Another board at the same station receives shared content, but can still change language order and exit left/right columns in its own main interface.

### Drawing a Usable District Map

1. Use the station rectangle to define the body, fill in the station name, and submit. To rotate, select the placed body, then Ctrl+drag a vertex.
2. Add main roads and branch roads, determining corners first before drawing point by point. Add a metro line the same way and configure the line color. Leave a sufficiently long straight section on roads for automatic road name placement.
3. Connect a straight exit and a bent exit to the station edge, e.g., `B2` and "东" (East). After selecting an exit with an elevator, the preview should show the exit number and elevator icon.
4. Draw water bodies with the lake/river tool, and mark bus stops, parking lots, etc. with the legend tools. Right-click an existing element to continue modifying it.
5. Return to the main interface to fill in surroundings and buses for both exits, and select left/right column positions. After saving, check the board from both faces and compare the data synced from another board at the same station.

## Language & Layout

| Scenario | Language Source |
| --- | --- |
| Items, operation prompts, district map editor | Follows Minecraft's selected Simplified Chinese, Hong Kong Traditional Chinese, Classical Chinese, or American English. |
| TVM ticketing and top-up | The interface displays according to Minecraft language, with fares shared across the same network. English journey details may include Chinese station names in parentheses; if they do not fit, a smaller font wraps to a new line. Network map selection or hover only shows the current language's station names. |
| PIDS | Terminus names are read from MTR's per-language data. Original text on ad photos displays with the image, and code-drawn promotional messages are arranged according to the screen's layout. |
| MTR Signs | On the physical sign, brush Shift+Right-Click toggles between "Chinese—Uyghur—English" and "Uyghur—Chinese—English". Applies to sign faces with this mod's logo, with both sides synced. |
| Station Information Board | Choose one of two language orders in the first-level editor. The exit column has larger Chinese, with Uyghur and English scaled down and arranged in the selected order. The automatic network map uses MTR's station name content, with trilingual labels uniformly fitted within the frame. |

In MTR data, separate Chinese, Uyghur, and English with the half-width `|`. To avoid multilingual field misalignment, enter trilingual data in this order. The railway dashboard and PIDS editor can be used to view the complete entered names. In-world dynamic station signs use DengXian for Chinese and English, with Uyghur using glyphs that support ligatures. The TVM interface and information board editor use the game font.

## Complete Item & Wayfinding Index

With permission, use `/give @s umtr:item_path`, or find items by name in the Creative tab. Below are all **34 item IDs**. The two same-named platform blocks can be distinguished by thumbnail, side profile, or ID.

| Category | In-Game Name or Style | Registered ID |
| --- | --- | --- |
| Ticketing | Ticket Machine (Urumqi) | `umtr:ticket_machine_urumqi` |
| Ticketing | Urumqi · Hongshan Card (Transit Union) | `umtr:hongshan_card_urumqi` |
| Ticketing | Octopus · Transit Union | `umtr:octopus_card_urumqi` |
| Ticketing | Single-Journey Ticket (issued by ticket machine) | `umtr:single_ticket_urumqi` |
| Ticketing | Gate (Urumqi) | `umtr:ticket_gate_urumqi_line_2` |
| Ticketing | Gate Indicator Sign | `umtr:ticket_gate_indicator_urumqi` |
| Ticketing | Gate Indicator Sign Pole | `umtr:ticket_gate_indicator_pole_urumqi` |
| Entrance Hanging Sign | Line 1 style | `umtr:station_name_entrance_line_1_hanging` |
| Entrance Hanging Sign | Line 2 style | `umtr:station_name_entrance_line_2_hanging` |
| Screen Door | Line 1 sliding door | `umtr:psd_door_urumqi_line_1` |
| Screen Door | Line 1 fixed glass | `umtr:psd_glass_urumqi_line_1` |
| Screen Door | Line 1 end glass | `umtr:psd_glass_end_urumqi_line_1` |
| Screen Door | Line 2 sliding door | `umtr:psd_door_urumqi_line_2` |
| Screen Door | Line 2 fixed glass | `umtr:psd_glass_urumqi_line_2` |
| Screen Door | Line 2 end glass | `umtr:psd_glass_end_urumqi_line_2` |
| Station Name Sign | Line 1 blue style | `umtr:station_name_wall_blue` |
| Station Name Sign | Line 2 yellow style | `umtr:station_name_wall_yellow` |
| Route Map | Route Map (Urumqi) | `umtr:route_map_urumqi` |
| Platform | Platform Block (Urumqi), full model | `umtr:platform_urumqi` |
| Platform | Platform Block (Urumqi), indented model | `umtr:platform_urumqi_indented` |
| Transfer | Transfer Wall Sticker (Urumqi, large) | `umtr:transfer_sticker_urumqi_large` |
| Transfer | Transfer Wall Sticker (Urumqi, small) | `umtr:transfer_sticker_urumqi_small` |
| Transfer | Transfer Wall Sticker (Urumqi, Airport Express) | `umtr:transfer_sticker_urumqi_airport` |
| Transfer | Transfer Wall Sticker (Urumqi, Airport Express, diagonal) | `umtr:transfer_sticker_urumqi_airport_diagonal` |
| Transfer | Transfer Floor Sticker (Urumqi) | `umtr:transfer_sticker_urumqi_floor` |
| Wayfinding & Warning | Street Direction Sign | `umtr:station_direction_urumqi_line_1` |
| Wayfinding & Warning | Street Direction Sign Pole | `umtr:station_direction_pole_urumqi` |
| Wayfinding & Warning | No Staying Here | `umtr:no_stay_urumqi` |
| Furniture | Waiting Bench (Line 2) | `umtr:bench_urumqi_line_2` |
| Furniture | Barricade (Urumqi) | `umtr:barricade_urumqi` |
| Passenger Info | Passenger Information Display (Urumqi, Line 1) | `umtr:pids_urumqi_line_1` |
| Passenger Info | Passenger Information Display (Urumqi, Line 2) | `umtr:pids_urumqi_line_2` |
| Passenger Info | Passenger Information Display Pole (Urumqi) | `umtr:pids_pole_urumqi` |
| Passenger Info | Station Information Board (Urumqi) | `umtr:info_board_urumqi` |

Three auxiliary blocks generated with devices are also registered: two lintels `umtr:psd_top_urumqi_line_1`, `umtr:psd_top_urumqi_line_2`, and the gate upper part `umtr:ticket_gate_urumqi_upper`. The waiting bench uses the seat entity `umtr:seat`, and both the ticket clerk profession and workstation POI are `umtr:urumqi_ticket_clerk`. Devices with block IDs should be placed using the corresponding items so that linked parts are generated correctly. Single-journey tickets require station and dimension data; use valid tickets issued by machines.

### Sign Resource IDs

Below are the identifier IDs used by the MTR sign selector, which can be used to check sign face data.

| Identifier | Resource ID |
| --- | --- |
| 出 / EXIT | `urumqi_exit` |
| Entrance | `urumqi_entrance_left`, `urumqi_entrance_right` |
| Boarding | `urumqi_boarding`, `urumqi_boarding_right` |
| Bound | `urumqi_bound_left`, `urumqi_bound_right` |
| High-Speed Rail | `urumqi_high_speed_left`, `urumqi_high_speed_right` |
| Ticket Vendor | `urumqi_ticket_vendor_left`, `urumqi_ticket_vendor_right` |
| Line Color Card | `urumqi_line_card_left`, `urumqi_line_card_right` |
| Three General Placeholder Patterns | `umtr_placeholder_rail`, `umtr_placeholder_map`, `umtr_placeholder_information` |

Identifiers with language-order suffixes `_ug_first` and `_zh_first` are sign face variants. Early separate Line 1 and Line 2 identifier IDs are retained as compatibility aliases for existing MTR sign faces. The complete alias table is in the source's `UrumqiWayfindingType`.

## Technical Information & Save Data

| Module | Implementation & Maintenance Info |
| --- | --- |
| Standalone Project | `umtr` is a Forge project. Metadata is in `META-INF/mods.toml`, resources in `assets/umtr`, and data in `data/umtr`. The JAR manifest provides the actual version, and `pack.mcmeta` resource format is 15. |
| MTR Integration | Reads stations, platforms, exits, line colors, and arrival data within the dimension. The client registers Urumqi wayfinding when MTR sign resources reload, and hooks into rendering, the sign menu, and Uyghur filtering via `umtr.mixins.json`. Current implementation is matched to the MTR 4.0.5 interface. |
| Ticketing | `UrumqiTicketing` validates devices, sessions, fares, and ticket cards on the server; the client only submits payment choices. Caches rebuild when network topology changes, and `UrumqiFareNetwork` caches fare tables by origin. Hongshan uses card balance; Octopus reuses the MTR account and zone records. |
| Save Data | The PIDS block entity saves platform IDs, left/right layout, and easter egg flags, with up to 64 platform IDs. Shared data for same-station information boards is saved by world dimension and MTR station ID under the data name `umtr_station_boards`. Board language order, columns, and toggles are recorded by the block itself. Saves validate elements, exit numbers, links, data lengths, and edit versions. |
| Dynamic Textures | Displays are drawn on the client. PIDS caches text outlines, shares code-drawn static ad frames by layout, and keeps only the current generated frame per layout. Selecting the nearest two trains traverses the arrival list once. Models and display layers are drawn separately, and dynamic frames and inventory icons use independent resources. |
| Fonts | The release JAR contains DengXian regular and bold. Platform doors, route maps, station name signs, information board appearance, and specified PIDS info use bold according to their layouts. The ticket machine GUI and information board editor use the game font. Dynamic Uyghur is typeset by font resources such as Noto Sans Arabic. |
| Packaging | 29 new item icons are precisely centered on 64×64 transparent canvases. The three ticket cards and two platform blocks remain as-is. The Creative tab uses a dedicated model without registering an extra icon item. The mod icon is `umtr-logo.png`. |
| Legacy Saves | The standalone version's namespace is `umtr`. Older worlds using `tjmetro` for blocks, items, block entities, and ticketing records require checking historical IDs during maintenance. Some older Urumqi identifiers for MTR signs use compatibility aliases. |
| License & External Links | The JAR bundles the upstream MIT license and the OFL notice for bundled open-source fonts. Project images, trademarks, and the DengXian font are handled under their respective applicable terms. Metadata has the issue tracker filled in; the project homepage and update source fields are currently empty. |

### Version File & Verification Scope

This guide corresponds to `Urumqi-Metro-1.0.0-release-forge-1.20.1.jar`. Forge reads the actual release version from the JAR manifest. The official package has passed resource integrity checks and has been confirmed on Forge 1.20.1 and MTR 4.0.5 clients for version recognition, lintel rendering, next-station and terminus layouts of both station name sign styles, and screen door item tooltips. All 34 item IDs and the wayfinding index can be verified in the official JAR.

## Troubleshooting

| Symptom | Priority Checks |
| --- | --- |
| PIDS clock and ads work but train info is blank | Use the brush to confirm the correct platform for the waiting direction is selected. Check whether MTR has stopping trains and valid arrival data. |
| Station name sign or entrance hanging sign lacks station info | Confirm the device is in a valid station area with line service. Entrance hanging signs also require the corresponding exit to be configured. |
| "Boarding" icon color is wrong | In the MTR sign's line selection interface, confirm the selected line matches its actual line color. |
| Street direction sign cannot find stations | Check whether the target is within 350 blocks and has available line service. |
| Floor sticker text does not merge | Check whether they are same-orientation and connected end to end. After connecting, brush right-click any segment to reselect the line. |
| Only screen doors, no platform ground markings | Check whether the block below the door is the same mod's full or indented platform block, and whether it is aligned with the sliding door. Marking layout in the fixed glass area and on the track side depends on boarding/alighting positions. |
| Ticket machine reports session expired or fare changed | Approach, confirm the machine is operating, and reopen the interface. If the MTR network was just edited, purchase at the new quote. |
| Station found in purchase list but no name on map hover | Check whether the station has the current language's station name filled in MTR. |
| Single-journey ticket or transit card cannot exit | Check station, gate mode, entry record, held ticket card, and balance. Single-journey tickets must exit at the ticket's destination station. |
| Two information boards at the same station have different layouts | Language order, two-face display state, and exit columns are each board's own settings. If even the map or exit surroundings text differs, check whether both boards are in the same dimension and the same MTR station area. |
| Information board map not saved | Check whether the draft was submitted, whether exit numbers are duplicated, whether the image link meets requirements, and whether the board has been modified by others. |
| Two platform blocks have the same name | Advanced item tooltips show the ID. The one with the `_indented` suffix is the indented style. |

When reporting an issue, include the mod and MTR versions, device ID, platform or route configuration, and reproduction steps. [Urumqi Metro Issue Tracker](https://github.com/SuoHouDaiShi/UrumqiMetro_IssueTracker/issues)