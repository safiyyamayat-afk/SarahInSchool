# My Little Learning Universe — Two Magical Worlds (Learn • Read • Grow)

## Two Separate Worlds Under One Child Profile
1. **🌍 My Learning World**: General secular Grade R + Grade 1 Bridge adventure (Interactive 1–120 Rainbow Chart, Daily Plan with 2 Numeracy + 2 Literacy worksheets + 1 Sarah Mini-Book + 3-day Big Stars & Pizza rewards, 10-organ Human Body, Science Lab, Space, South Africa, Stories & Art Studio).
2. **🕌 My Islamic World**: Dedicated emerald-gold Islamic garden with Qur'an Foundations (41 lessons + Makharij + RTL Trace), all 21 complete Surahs with real human Qari word-by-word audio, Asma-ul-Husna (with Meaning Match & Memory Games), **🌸 My Beautiful Islamic Manners** (7 interactive topics), **🤲 My Everyday Duas (*Essentials of a Muslim*)**, and 4 *Tas-heel* Islamic books.

## Verified Arabic Pronunciation Policy
- Browser text-to-speech is strictly **disabled** for all Arabic pronunciation so no robotic/incorrect Arabic is ever taught.
- All **21 Surahs** use verified human Qari MP3 recordings (`audio.qurancdn.com/wbw/` & `everyayah.com`).
- Use **Parent Dashboard → 🎙️ Arabic Audio Quality Control Studio** to upload verified `.mp3/.wav/.m4a` clips or record directly with a qualified teacher for Asma-ul-Husna, Letters, and Duas, then mark them **Approved**.

## Optional 1-Minute Permanent Cross-Device Cloud Sync (Free Supabase)
Progress already saves automatically to **LocalStorage + IndexedDB** and supports 1-tap JSON Backup & Restore. To enable automatic cross-device sync on GitHub Pages:
1. Create a free project at `https://supabase.com` and run this SQL in the SQL Editor:
```sql
create table if not exists learning_universe_sync (
  sync_code text primary key,
  payload jsonb not null,
  updated_at timestamptz default now()
);
alter table learning_universe_sync enable row level security;
create policy "allow_sync" on learning_universe_sync for all using (true) with check (true);
```
2. Open **🔒 Parent (PIN: `1234`) → ☁️ Cloud Sync**, paste your Supabase URL, Anon Key, and a Family Sync Code, and click **Save & Sync Now**!
