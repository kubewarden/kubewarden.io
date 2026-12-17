# Kubewarden branding guidelines

## Brand identity

Follow the existing [Kubewarden website design system](https://github.com/kubewarden/kubewarden.io)
Use official [CNCF Kubewarden logos](https://github.com/cncf/artwork/blob/main/examples/sandbox_k.md#kubewarden-logos)

## Colors

| Brand color | Hex |
|---|---|
| Crimson (primary, logo) | `#BC2A46` |
| Deep crimson (light theme accent) | `#982239` |
| Light crimson (dark theme accent) | `#ED6A82` |

| Role | Light | Dark |
|---|---|---|
| Background | `#FFFFFF` | `#141418` |
| Secondary surface | `#F6F7F9` | `#1D1D24` |
| Accent/elevated surface | `#FDF1F4` | `#25252F` |
| Primary text | `#0F0F0F` | `#F3F1F5` |
| Secondary text | `#4A4A4A` | `#D0CBD4` |
| Border | `#E5E7EC` | `#42404C` |

| Semantic role | Light | Dark |
|---|---|---|
| Allowed / success | `#1B7743` | `#8FDFB0` |
| Warning / monitoring | `#945209` | `#FFC78E` |
| Information / learning | `#2F6FB0` | `#A5CEFF` |
| Blocked / rejected | `#BC2A46` | `#ED6A82` |
| Inactive / neutral | `#5A5E68` | `#B3ADBD` |

- use light backgrounds for documentation and detailed diagrams
- use dark backgrounds for videos and presentations
- reinforce semantic colors with icons or labels.


## Typography

The following fonts have been used since the project inception:

| Role | Font | Weight |
|---|---|---:|
| Headline | SUSE | 700 |
| Subheading | SUSE | 600 |
| Diagram label | SUSE | 500–600 |
| Body / caption | SUSE | 400 |
| Code / terminal | SUSE Mono | 400 |

[SUSE Font Repository](https://github.com/SUSE/suse-font)

## Iconography

- use [Lucide](https://lucide.dev/icons/) outline icons: 24 × 24 viewBox, 1.6 stroke width, rounded caps and joins
- use crimson for Kubewarden component icons, neutral colors for infrastructure, and semantic colors for state
- alternative: use [material icons](https://fonts.google.com/icons)

| Component | Lucide icon |
|---|---|
| Admission Controller | `shield-check` |
| Runtime Enforcer | `box` |
| Network Enforcer | `share-2` |
| SBOM Scanner | `file-search` |

- use official third-party artwork for Kubernetes, Istio, Cilium, Calico and other projects
