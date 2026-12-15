Technique: Text visible in a bit plane
I drew the original image myself: a dark gradient with a few soft glowing orbs.
I rendered the flag as block text and wrote it into the least significant bit of the blue channel, clearing that bit everywhere else so the plane stays clean.
To recover the flag, extract bit 0 of the blue channel of every pixel and view it as a grayscale image — the flag text appears directly.
The visible image is unchanged because flipping a channel's lowest bit alters each colour value by at most one level.
I verified recovery with a small Node.js script before submitting.
