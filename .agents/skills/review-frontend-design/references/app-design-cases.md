# App design cases

Pick cases that match the user's task, screen size, and input method. Each entry records a pattern supported by public material and a suggested use. The entries are based on documentation, published screens, and product descriptions. Device testing and exact visual tokens are unverified.

Add new examples under the closest section. Record the app and platform, the pattern, where it helps, and a source the reader can check.

## Maps, live status, and control interfaces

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

## Content discovery and playback

| App and platform | Documented pattern | Where to apply it |
|---|---|---|
| Xiaoyuzhou · mobile | Daily discovery helps listeners choose a show. Listeners can mark highlights and discuss moments in an episode. | Audio, lessons, or recordings where a comment or highlight should point to a time in the content. [Product listing](https://apps.apple.com/cn/app/id1488894313) |
| YouTube · desktop web | Search and side navigation support targeted lookup and ongoing browsing. Results can be filtered by video, channel, or playlist. | Large media libraries with both specific queries and open-ended browsing. [Desktop guide](https://support.google.com/youtube/answer/2398242?co=GENIE.Platform%3DDesktop&hl=en) |
| SSPAI · web | Editorial series and the Matrix community give readers different paths into the content. | Knowledge bases and communities with themed series and a separate path to community contributions. [Series](https://sspai.com/series) · [Matrix](https://sspai.com/post/65521) |
| Apple App Store · iPhone Today | Featured artwork, editorial stories, and collections give selected items a clear visual hierarchy. | Curated discovery pages and feature highlights. [Today](https://apps.apple.com/us/iphone/today) |
| Apple Podcasts · iPhone | A MiniPlayer preserves basic controls and expands into Now Playing, with access to the queue. | Media playback and long-running tasks that remain accessible when a user leaves the detail view. [Playback guide](https://support.apple.com/guide/iphone/play-podcasts-on-iphone-iph3a22707a5/ios) |
| Apple TV app · tvOS | A sidebar switches sections, horizontal rows group content, and Continue Watching resumes progress. | Large-screen media browsing with directional focus and a clear way to resume. [tvOS app guide](https://support.apple.com/en-lamr/guide/tv/atvb7d7bec9f/tvos) |

## Communication, workspaces, and personal tools

| App and platform | Documented pattern | Where to apply it |
|---|---|---|
| Weixin / WeChat · mobile | Conversation supports text, voice, images, and location. Official Accounts and Mini Programs provide entry points to content and services. | Team chat and support tools that keep conversation actions close to the thread. [Product listing](https://apps.apple.com/us/app/wechat/id414478124) |
| GitHub · desktop web | Pull request changes can be reviewed by file, commented on inline, and marked as viewed. | Reviews and change approvals with feedback attached to the affected line or item. [Review guide with screenshots](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) |
| ChatGPT · web | Sidebar search can retrieve prior conversations, projects, and available files. | Workspaces that let users recover previous context while working on the current task. [Sidebar search](https://help.openai.com/en/articles/10056348-finding-your-chats-projects-and-files-in-chatgpt) |
| Apple Wallet · iPhone | Tickets, cards, and keys are actionable items. Supported passes can be opened from a notification. | Boarding passes, admission tickets, and coupons where the relevant credential needs to be ready at use time. [Wallet guide](https://support.apple.com/en-gb/guide/iphone/iphe7aa3336/ios) |
| Apple Photos · iPhone | Collections offer a path into the library, and users can pin and reorder frequently used collections. | File and media libraries that combine default organisation with personal shortcuts. [Collections guide](https://support.apple.com/en-ca/guide/iphone/iph4f36c4148/ios) |
| Apple Settings · iPhone | Settings are grouped by topic, with search at the top that can open the relevant setting. | Administration and preferences screens that need both browsable categories and direct lookup. [Settings guide with screenshots](https://support.apple.com/guide/iphone/find-settings-iph079e1fe9d/ios) |
