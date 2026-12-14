# Frontend Design

## Scope and responsive layouts

- Apply when designing or changing a web interface. Check the project's design system, components, responsive breakpoints, and browser support targets first. Follow the project's conventions where they exist.
- Automatically select `review-frontend-design` when available for design or review of a user-facing web interface or interaction. For a new feature with an undecided product workflow, first establish the requirements with `draft-prd`.
- Use the fallback breakpoints below only when the project has no breakpoint policy. Measure the CSS viewport width, and use the device names as layout labels.

| Layout | CSS viewport width |
|---|---|
| Mobile | `< 768px` |
| Tablet | `768px ≤ width < 1024px` |
| Desktop | `≥ 1024px` |

- Start with the mobile layout. Design, implement, and check the affected interface in all three layouts. Keep the main task usable in each layout. Check portrait, landscape, and widths just below and at each breakpoint. Add wider layouts with `min-width` when using the fallback breakpoints.
- Give the main task priority on narrow screens. On wider screens, show related context alongside it when that helps the task, such as a list and its detail view or a summary and its trend.

## Reuse components, styles, and page patterns

- Before proposing a UI change, check the project's design rules and the closest existing pages. Identify the shared components, layout and interaction patterns, style classes or utilities, and design tokens those pages already use.
- Reuse an existing component or style directly when it meets the requirement. When a similar page owns its implementation locally, follow its layout or interaction pattern and compose it from existing building blocks. Keep page-specific differences local when sharing them would add unnecessary complexity.
- If there is a gap, compare extending the shared component or style with a local implementation. Expand shared code when the difference fits its responsibility and existing callers can keep their expected behaviour. Check affected existing pages for appearance, interaction states, and accessibility. If a new implementation is needed, reuse the compatible primitives, styles, and tokens, and explain the gap in the plan.

## Browser compatibility and verification

- Cover Safari on iOS, iPadOS, and macOS, Chrome on Android, and any other browsers required by the project. Check CSS and Web API support against the project's supported browser and OS versions. Use feature detection and provide a usable fallback where support varies.
- For the affected flows, check safe areas, browser chrome and viewport sizing, the on-screen keyboard, scrolling, and touch. Make essential actions available without hover.
- Exercise the key flows on representative viewports and target browsers. Use real devices where available for platform-specific behaviour, and state which checks ran on real devices, which used emulation, and which are still unverified.

## Design references and interface clarity

- Start with the simplest interface that lets users complete the most common tasks. Show the information and controls they need by default. Add complexity when an explicit requirement or the task calls for it.
- Make the current task and primary action easy to identify. Put frequently used actions where users naturally look, and use labels that make the outcome clear. Reduce the steps and decisions needed to complete common tasks. Keep necessary confirmation for actions with significant consequences.
- Provide sensible defaults for common tasks. Offer additional controls or customization through advanced options, settings, or a dedicated entry point when users need them.
- Compare best practices from similar applications and use the pattern that best fits the user's task, platform, and project conventions as the basis for the primary recommendation. Consult the [app design cases](#app-design-cases) when relevant.
- Consult current official guidance when designing or revising visuals, layouts, interactions, motion, and accessibility. Prefer patterns that fit the task and the project's visual and interaction conventions.
  - Within the project's conventions, prefer Apple's [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and [Design Resources](https://developer.apple.com/design/resources/) as references for the full design system.
    - **Visual design and design language.** Study composition, grids, visual hierarchy, [typography](https://developer.apple.com/design/human-interface-guidelines/typography), [color](https://developer.apple.com/design/human-interface-guidelines/color), icons, imagery, and [materials](https://developer.apple.com/design/human-interface-guidelines/materials). Choose a coherent treatment across screens.
    - **Components and patterns.** Study how components, their states, and recurring patterns work together, including navigation, lists and detail views, forms, overlays, and feedback. Choose patterns that fit the task, platform, and accessibility needs.
    - **iOS, iPadOS, and macOS** for everyday layouts, navigation, interactions, and accessibility.
    - [**Apple Watch (watchOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos) for glanceable status and quick actions that take one or two steps.
    - [**CarPlay**](https://developer.apple.com/design/human-interface-guidelines/carplay) for easy-to-scan information and short interactions in control interfaces.
    - [**Apple TV (tvOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos) for readability at a distance, clearly visible focus, and predictable directional navigation.
    - [**Apple Vision Pro (visionOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-visionos) for spatial hierarchy, comfortable motion, and choosing the level of immersion that suits the task.
  - Google [Android Design](https://developer.android.com/design/ui/mobile) and [Material Design](https://m3.material.io/).
  - Microsoft [Fluent Design](https://fluent2.microsoft.design/) and [Fluent UI](https://fluent2.microsoft.design/components/web/react).
- For dashboards, monitoring views, and control interfaces, keep key status in a consistent, easy-to-scan location. Group related information with spacing, and keep readings legible over changing backgrounds such as maps and video.
- Separate high-impact commands from areas used for frequent clicks or taps. Show when a command has been sent, is running, succeeds, or fails. Flag stale data and lost connections when they affect the operator's view.
- Show what the user can do next in loading, empty, error, and success states where relevant.
- Preserve the user's selection, browsing position, or task progress when opening details or secondary actions and when returning to the main view.
- Where users both look for known items and explore unfamiliar ones, offer direct search and a browsable structure such as categories, collections, or recommendations.
- Translate visual roles such as primary and secondary text, surfaces, primary actions, selection, dividers, overlays, and status into the project's semantic design tokens. Reuse shared scales for typography, spacing, corner radii, elevation, and motion. Define missing tokens in the project's shared theme or token source when needed.
- Check touch targets, keyboard navigation and visible focus, screen reader labels and status announcements, contrast, and reduced motion. Use motion when it helps explain a change or guides attention.

## App design cases

Pick cases that match the user's task, screen size, and input method. Each entry records a pattern supported by public material and a suggested use. The entries are based on documentation, published screens, and product descriptions. Device testing and exact visual tokens are unverified.

Add new examples under the closest section. Record the app and platform, the pattern, where it helps, and a source the reader can check.

### Maps, live status, and control interfaces

| App and platform | Documented pattern | Where to apply it |
|---|---|---|
| Apple Maps · iPhone and iPad | Place cards make location details and directions available from the map. | Venue maps and location directories where details need to stay anchored to a place. [iPhone place cards](https://support.apple.com/en-mo/guide/iphone/iph8c9c2528b/ios) · [iPad Maps](https://support.apple.com/en-gb/guide/ipad/ipadd541a6af/ipados) |
| Apple Find My · iPhone and iPad | Select a device, see its location, and request a sound or directions. An offline sound request is shown as pending. | Asset tracking and remote commands with explicit pending states. [iPhone](https://support.apple.com/guide/iphone/locate-a-device-iph09b087eda/ios) · [iPad](https://support.apple.com/en-au/guide/ipad/ipad445ff36d/ipados) |
| Amap · mobile | Routes and navigation are presented alongside trip-related services such as parking and charging. | Trip planning, bookings, and deliveries. Surface useful actions at the stage where they matter. [Product overview](https://mobile.amap.com/cn/index) |
| Google Maps · desktop web | Search results link map markers to place details. Places can be saved in lists. | Comparing and shortlisting locations or other geographically anchored options. [Search](https://support.google.com/maps/answer/3092445?hl=en) · [Saved places](https://support.google.com/maps/answer/3184808?hl=en) |
| Apple Weather · iPhone, iPad, and Mac | iPhone puts current conditions above hourly and daily forecasts. iPad can show forecasts beside maps. Mac offers a weather map view. | Dashboards that lead with a summary on narrow screens and show trends or geographic detail alongside it on wider screens. [iPhone](https://support.apple.com/guide/iphone/check-the-weather-iph1ac0b35f/ios) · [iPad](https://support.apple.com/en-bh/guide/ipad/ipadcb13eaca/ipados) · [Mac](https://support.apple.com/en-is/guide/weather-mac/apdwb257a5d9/mac) |
| Tesla Model 3 touchscreen | Vehicle status remains visible, the bottom bar holds frequent actions, and apps or temporary controls open over the map. | Dashboards that keep status and shortcuts accessible while operators use secondary controls. [Touchscreen guide](https://www.tesla.com/ownersmanual/model3/en_gb/GUID-518C51C1-E9AC-4A68-AE12-07F4FF8C881E.html) |
| firefly aster OS · cockpit | The home screen adapts to the situation. Visual, sound, and haptic feedback work together. | Context-aware home screens and coordinated feedback that makes state changes clear. [Design case](https://www.firefly.world/news/20261109001) |
| SpaceX Crew Dragon · crew displays | Readings remain legible over a live camera feed. Critical commands are placed away from high-activity areas. | Dense monitoring and control views where readings must stay clear and critical actions need deliberate placement. [Display team notes](https://www.reddit.com/r/spacex/comments/ncj4vz/we_are_the_spacex_software_team_ask_us_anything/) · [Public simulator](https://iss-sim.spacex.com/) |

### Content discovery and playback

| App and platform | Documented pattern | Where to apply it |
|---|---|---|
| Xiaoyuzhou · mobile | Daily discovery helps listeners choose a show. Listeners can mark highlights and discuss moments in an episode. | Audio, lessons, or recordings where a comment or highlight should point to a time in the content. [Product listing](https://apps.apple.com/cn/app/id1488894313) |
| YouTube · desktop web | Search and side navigation support targeted lookup and ongoing browsing. Results can be filtered by video, channel, or playlist. | Large media libraries with both specific queries and open-ended browsing. [Desktop guide](https://support.google.com/youtube/answer/2398242?co=GENIE.Platform%3DDesktop&hl=en) |
| SSPAI · web | Editorial series and the Matrix community give readers different paths into the content. | Knowledge bases and communities with themed series and a separate path to community contributions. [Series](https://sspai.com/series) · [Matrix](https://sspai.com/post/65521) |
| Apple App Store · iPhone Today | Featured artwork, editorial stories, and collections give selected items a clear visual hierarchy. | Curated discovery pages and feature highlights. [Today](https://apps.apple.com/us/iphone/today) |
| Apple Podcasts · iPhone | A MiniPlayer preserves basic controls and expands into Now Playing, with access to the queue. | Media playback and long-running tasks that remain accessible when a user leaves the detail view. [Playback guide](https://support.apple.com/guide/iphone/play-podcasts-on-iphone-iph3a22707a5/ios) |
| Apple TV app · tvOS | A sidebar switches sections, horizontal rows group content, and Continue Watching resumes progress. | Large-screen media browsing with directional focus and a clear way to resume. [tvOS app guide](https://support.apple.com/en-lamr/guide/tv/atvb7d7bec9f/tvos) |

### Communication, workspaces, and personal tools

| App and platform | Documented pattern | Where to apply it |
|---|---|---|
| Weixin / WeChat · mobile | Conversation supports text, voice, images, and location. Official Accounts and Mini Programs provide entry points to content and services. | Team chat and support tools that keep conversation actions close to the thread. [Product listing](https://apps.apple.com/us/app/wechat/id414478124) |
| GitHub · desktop web | Pull request changes can be reviewed by file, commented on inline, and marked as viewed. | Reviews and change approvals with feedback attached to the affected line or item. [Review guide with screenshots](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) |
| ChatGPT · web | Sidebar search can retrieve prior conversations, projects, and available files. | Workspaces that let users recover previous context while working on the current task. [Sidebar search](https://help.openai.com/en/articles/10056348-finding-your-chats-projects-and-files-in-chatgpt) |
| Apple Wallet · iPhone | Tickets, cards, and keys are actionable items. Supported passes can be opened from a notification. | Boarding passes, admission tickets, and coupons where the relevant credential needs to be ready at use time. [Wallet guide](https://support.apple.com/en-gb/guide/iphone/iphe7aa3336/ios) |
| Apple Photos · iPhone | Collections offer a path into the library, and users can pin and reorder frequently used collections. | File and media libraries that combine default organisation with personal shortcuts. [Collections guide](https://support.apple.com/en-ca/guide/iphone/iph4f36c4148/ios) |
| Apple Settings · iPhone | Settings are grouped by topic, with search at the top that can open the relevant setting. | Administration and preferences screens that need both browsable categories and direct lookup. [Settings guide with screenshots](https://support.apple.com/guide/iphone/find-settings-iph079e1fe9d/ios) |
