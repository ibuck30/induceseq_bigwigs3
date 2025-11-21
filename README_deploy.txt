InduceSeq track hub for hg19 (release v1.0)

This package contains:
- hub.txt
- genomes.txt
- trackDb.txt

Hosting instructions:
1. Put these three files in the github pages branch (or repo root) of:
   https://github.com/ibuck30/induceseq_bigwigs3
   and enable GitHub Pages (serve from main branch root) OR keep them in main and use raw.githubusercontent.com links.
2. Ensure release 'v1.0' of repo 'ibuck30/induceseq_bigwigs3' contains the actual .bw binaries as release assets.
3. Add hub to UCSC Genome Browser via My Data → Track Hubs using the hub URL:
   https://ibuck30.github.io/induceseq_bigwigs3/hub.txt

Notes:
- bigDataUrl entries point to release asset URLs:
  https://github.com/ibuck30/induceseq_bigwigs3/releases/download/v1.0/<filename>.bw
- Internal track IDs are t01..t24; shortLabel/longLabel preserve filenames.
- Verify one release asset with:
  curl -I https://github.com/ibuck30/induceseq_bigwigs3/releases/download/v1.0/WT_Rep1_S1.bw
  curl -sSL --range 0-3 https://github.com/ibuck30/induceseq_bigwigs3/releases/download/v1.0/WT_Rep1_S1.bw | xxd

If you want different short labels or to include a README with sample metadata, tell me and I will regenerate.
