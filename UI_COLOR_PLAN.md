# UI Color Plan — Context Window + RAG AI Chatbot

## Chosen direction: Midnight Knowledge

A dark technical workspace with an arctic teal primary accent and a soft violet secondary accent. It keeps the original dark, sidebar-led Streamlit structure, but gives document retrieval and AI actions a distinct visual identity.

| Role | Color | Hex | Usage |
|---|---|---|---|
| Main background | Midnight Navy | `#0B1220` | Main app canvas |
| Sidebar / panels | Deep Slate | `#111C2E` | Sidebar and chat surfaces |
| Raised surfaces | Blue Slate | `#17263B` | Header, controls, hover surfaces |
| Primary accent | Arctic Teal | `#2DD4BF` | Main actions, progress, active states |
| Secondary accent | Soft Violet | `#A78BFA` | RAG/source indicators and document tags |
| Main text | Mist White | `#E5EEF7` | Body text and headings |
| Muted text | Steel Blue | `#91A4BA` | Captions, help text, metadata |
| Borders | Slate Line | `#26364A` | Dividers, cards and outlines |
| Warnings | Warm Amber | `#FBBF24` | Context-budget warnings and cautions |

## Why this palette

- Navy and slate backgrounds suit a long-session developer/knowledge tool and keep chat content visually prominent.
- Teal is reserved for the main action and active-state color, so upload/index actions are easy to find.
- Violet is a secondary signal for retrieved sources and document-grounded responses; it does not compete with the primary action.
- Amber is reserved for context warnings, rather than being used decoratively.
- Text and border colors maintain clear separation between content, panels and secondary metadata.

## Applied locations

- `.streamlit/config.toml`: base theme, main background, secondary background, primary accent and text.
- `app.py`: custom CSS for the header, sidebar, chat messages, buttons, metrics, uploader and source styling.

## Design rule

Do not use all accents everywhere. Teal means primary action, violet means document/source context, and amber means warning. Keep the rest neutral.
