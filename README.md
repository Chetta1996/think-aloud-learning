[think-aloud-learning-recovery-report.md](https://github.com/user-attachments/files/36195080/think-aloud-learning-recovery-report.md)
# Think Aloud Learning recovery report

**11 December 2026 · Partial homepage recovery**

The recovery files preserve the public homepage layout, wording, branding, artwork, and visible navigation as captured. The live site was inspected without modifying or publishing it.

| Component | Recovery status |
|---|---|
| Homepage styling and artwork | 13 original files recovered, including stylesheets, the Think Aloud logo, Verdala Palace, olive sprig, Grand Harbour footer and Playball webfont. The HTML embeds the assets used by the captured homepage wherever recovered. |
| Homepage controls | Profile and Tools use native browser popovers. Sign up opens the original sign-in route. The original dynamically populated account menu and sign-up modal were observed but their scripts were unavailable for export. |
| Journal and community wall | The journal carousel uses its original online iframe. The live journal feed, community posts, moderation and reactions were not recovered. The wall displays the empty state observed in the public session. |
| Other pages and exercises | The Language Garden, its seven skill archways, exercises, other public pages, and their animations and scripts were not copied. The recovered homepage links to the original public destinations. |
| Missing homepage assets | Favicon and the referenced bee-flight, bee-hover, bee-landing and bee-resting WebP files remain live dependencies or unresolved CSS references. Journal carousel files remain remote. |
| Server and integrations | Sign-in, email codes, Google sign-in, invitations, user progress and Sunlight, account data, posts, test services, and Stripe checkout or subscription processing were not migrated. Production data and credentials were not copied. |

## Verification

The public homepage and Language Garden loaded in the browser. The recovered files passed automated checks for asset presence, inline styles, popover targets, live-link parity between versions, and Vercel configuration. The ZIP directory was listed successfully. The browser blocked opening the local file URL, so rendered local appearance, animations, and interactive play-throughs remain unverified.

## Source and deployment limits

The workspace checkout contained no commits. The Sites connector identified version 135 and commit 50376ab967af333686f113dbd09f8aa835c4b28a, but the terminal could not resolve the Git host to fetch it. The browser exported the homepage media and styles, while script and HTML files were excluded by that export mechanism.

The ZIP is structured as a static GitHub and Vercel project. It should be deployed separately if previewed. Navigation and the journal embed depend on the original domain. The standalone HTML needs no companion files for its captured layout and embedded artwork, but needs Internet access for the linked routes and journal carousel. A complete recovery requires the original Sites repository or deployment archive, followed by separate configuration and verification of any services needed on the new host.
