// Granite Frost Crypto — sandbox entrypoint: copies the PREDICTED.json bind receipt to /output.
// Sandbox entrypoint for predicted-crypto-week-02 (program/v1, Node 22, standard library only).
// Copies PREDICTED.json from the repository root (/bot) to /output/PREDICTED.json.
// Live trading runs on your own infrastructure using starter/node/bot.mjs or starter/python/main.py;
// this sandbox runs with no network and env_secrets: false.

import { mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';

const BOT_DIR = process.env.MAKEFUN_BOT_DIR ?? '/bot';
const OUTPUT_DIR = process.env.MAKEFUN_OUTPUT_DIR ?? '/output';

// Validate the bind receipt before copying so a malformed PREDICTED.json
// fails loudly in the sandbox instead of grading as an empty entry.
const raw = readFileSync(join(BOT_DIR, 'PREDICTED.json'), 'utf8');
const parsed = JSON.parse(raw) as { handle?: unknown; order?: unknown; receipt?: unknown };
if (typeof parsed.handle !== 'string' || !parsed.order || !parsed.receipt) {
  console.error('PREDICTED.json must contain handle, order, and receipt.');
  process.exit(1);
}

mkdirSync(OUTPUT_DIR, { recursive: true });
writeFileSync(join(OUTPUT_DIR, 'PREDICTED.json'), raw);
console.log(`PREDICTED.json for ${parsed.handle} copied to ${OUTPUT_DIR}.`);
