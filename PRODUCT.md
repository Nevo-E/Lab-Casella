# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: speedsoft players looking for a high-performance build (mechanics + electronics) tuned to their play style, platform and scenario. They compare labs on technical credibility and want to talk to the technician directly before committing.
Secondary (not the focus, still served): airsoft players needing repair, customisation, training, or on-field service.

## Product Purpose
Laboratorio Casella is a technical airsoft (ASG) workshop in Vigonza (PD): preparation, repair, customisation, custom components, electronics, mobile workshop and training. The site exists to make a player trust the lab enough to call or message it about their replica. Success = a phone call or WhatsApp message.

## Positioning
The replica is treated as one system (shimming, air seal, piston, gears, motor, barrel, hop-up, electronics) and tuned around the player, built by a technician with long experience in both airsoft and electronics, with an in-house R&D division (D.I.T. — Divisione Innovazione Tecnologica).

## Operating Context
Players reach the lab by phone/WhatsApp, the contact form (Supabase edge function → email via Resend, nothing stored in a database), or in person at the workshop. Google Maps embed shows the location.

## Capabilities and Constraints
- Static site: index.html + privacy.html + IMAGES/. No build step. Hosted from the GitHub repo.
- Contact form endpoint: https://npglpqihbanprfzxkhvt.supabase.co/functions/v1/contact-form, payload {name,email,subject,message,honey}. Must keep working, with privacy checkbox.
- Primary action: call / WhatsApp +39 328 013 3770. Form is secondary.
- Contact email shown publicly: assistenza@laboratoriocasella.it.
- Platforms served: AEG, GBB (e.g. Tokyo Marui MP7A1 GBB), Leviathan electronics (V2/V3, NGRS, EVO Scorpion), custom parts.
- Training levels: Basic, Medium, Pro.

## Brand Commitments
- Name: Laboratorio Casella; legal: Laboratorio Casella di Casella Matteo, P.IVA 05284480281, Via del Progresso 12, 35010 Vigonza (PD).
- Logo: IMAGES/Logo-Lab-Casella-removebg-preview.png; icon IMAGES/Logo-Icon.jpg.
- Language: Italian. Feel requested by owner: clean and professional.

## Evidence on Hand
- Figures stated by the lab: 6.000+ replicas repaired, 17 years in airsoft, 26 years in electronics, single-shot response under 30 ms and useful range 64–68 m depending on configuration (speedsoft builds).
- One hero photo: IMAGES/Img-Hero-Lab-Casella.webp.
- No testimonials, prices, customer names or press on hand: do not invent them.

## Product Principles
1. Technical credibility first: specifics over adjectives.
2. Make reaching the technician effortless (call / WhatsApp in one tap, especially on mobile).
3. Speedsoft performance is the lead story; the full service range stays visible.
4. Never claim what the lab has not stated.
