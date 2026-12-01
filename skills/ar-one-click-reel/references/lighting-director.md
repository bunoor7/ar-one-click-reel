# Lighting director for paper scenes

Use this file to choose and write the light of one scene, of the style test frame, or of a whole film's key light. It exists because a generic "soft directional light" gives the same flat result in every scene, while the thirteen phrases below are tested wordings that fix a mood. The creator can also say «أضيء لي اللقطة» or «مدير الإضاءة» about any shot.

Read it at Stage 5 (storyboard lighting field), Stage 6 (style test frame) and Stage 7 (scene prompts). It sits on top of `art-direction.md` (Color and lighting): those rules still hold, so the paper keeps its texture, depth and cut-edge highlights under every light below.

## How to use it

1. Read the scene: subject, inside or outside, time of day, the materials (paper layers, metal foil, glass, fabric, wood, water, smoke) and the feeling the scene must leave.
2. Pick one light from the thirteen. When the creator asks for options, give three with clearly different moods: never two warm sunset looks, never two dark looks. Order them from the strongest pick.
3. A light needs a source the place can have: a window for window light and god rays, an open sky or a window for blue hour, a flame for candlelight, a reason for neon. If the scene lacks it, add the source in one natural paper detail (a cut-out window, a paper candle) without changing the story.
4. Copy the chosen phrase word for word into the `Lighting:` field of the scene prompt (`prompt-templates.md`) and into the storyboard's lighting column. Never reword it, never mix two phrases in one scene.
5. Add one concrete detail of how this light touches this scene's paper (for example: raking light that throws long shadows off the stacked paper layers).
6. Keep the approved palette hex values and the people rule. The light may tint highlights and shadows, but it never replaces the project's theme colors.
7. Do not ask the creator anything to settle a missing detail (time of day, mood). Decide it, say which choice you made in one line, and continue.
8. For a video clip, add one sentence on what moves inside the light (dust in the beams, a paper flame flickering, a neon tube buzzing). The camera stays locked unless continuous camera was chosen.
9. Vary the lights across the film so consecutive scenes do not share one mood, and keep one recurring light for a recurring place.

If three options are requested, return each in this form: heading with the number, English name and Arabic name; one line `Why` in the creator's language, under 20 words; then the finished prompt in a code block. No greeting, no summary, no questions. End with one line saying any of the thirteen phrases can replace the light in any prompt.

## The thirteen lights (phrases are verbatim)

1. Golden hour (الساعة الذهبية): golden hour lighting: low warm late-afternoon sun (about 3000K) raking in from one side at a shallow angle, long soft-edged shadows stretching across every surface, rich amber highlights glowing on metal and wood, a faint warm haze in the air, calm and nostalgic
2. Blue hour (الساعة الزرقا): blue hour lighting: just after sunset, no direct sun, only soft cool skylight (about 9000K) spilling in from a window, deep blue tones over everything, very soft shadows, metal and highlights dim and cold, quiet and melancholic
3. Moonlight (ضو القمر): moonlight: a single hard pale silver-blue light (about 7000K) falling from high above at a steep angle, crisp deep shadows, the scene mostly dark and almost monochrome with cool silvery highlights on the edges, mysterious and silent
4. Backlight (ضو من ورا): backlighting: a strong warm light placed behind the subject and pointing toward the camera, bright glowing rim outlines along every edge, the front faces falling into soft shadow, the air glowing where the light passes, dramatic and ethereal
5. Silhouette (سيلويت): silhouette lighting: the background brightly and evenly lit while the subject gets no front light at all, so every object reads as a dark clean shape with crisp edges against the glow, bold and striking
6. Top light (ضو من فوق): top lighting: one single hard light directly overhead pointing straight down, a bright pool on the horizontal surfaces, short dark shadows tucked right under each object, the background falling off into darkness, moody and theatrical
7. Soft light (ضو ناعم): soft lighting: a large diffused source from the front left, like a big softbox or an overcast window, gentle gradual shadows with feathered edges, low contrast, smooth creamy highlights, every detail clearly readable, calm, clean and flattering
8. Hard light (ضو قاسي): hard lighting: a small bare light source from the left with no diffusion, crisp black shadows with razor-sharp edges cast across the surfaces and the wall behind, high contrast, bright specular glints on metal, bold and dramatic
9. Low key (عتمة وبقعة ضو): low-key lighting: almost the whole frame in deep darkness, one tight spotlight pool isolating only the main subject, very high contrast, rich blacks and a fast falloff at the edge of the light, intimate and mysterious chiaroscuro
10. Window light (ضو الشباك): window light: natural daylight entering from one side through a patterned window screen, its pattern thrown as crisp bright shapes and shadows across the wall and the subject, warm and textured, a quiet lived-in interior mood
11. Candlelight (شمعة): candlelight: a single small candle flame as the only light source, very warm orange glow (about 1800K), light falling off into darkness within an arm's length, soft flickering highlights on nearby surfaces, intimate and cozy
12. Neon (نيون): neon lighting: two coloured neon sources off frame, electric teal from one side and deep violet from the other, saturated coloured reflections and glossy highlights on every surface, dark shadows between the colours, moody night atmosphere
13. God rays (أشعة في الدخان): god rays: visible shafts of sunlight cutting through haze from a high window, volumetric light beams with clear edges, glowing dust floating inside the beams, the rest of the room in soft shadow, majestic and cinematic
