name: Documentary v4.0 Master Parallel Render
on:
  workflow_dispatch:
    inputs:
      render_4k:
        description: 'Render 4K 60fps (false = 1080p60)'
        required: false
        default: 'false'

jobs:
  render-shards:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [SEG_00, SEG_01, SEG_02, SEG_03, SEG_04, SEG_05, SEG_06, SEG_07]
    steps:
      - name: Install FFmpeg, Kannada Fonts & Python Tools
        run: |
          sudo apt-get update -qq
          sudo apt-get install -y -qq ffmpeg fonts-noto-core fonts-dejavu-core
          pip install -q pillow gdown

      - name: Download Source Videos & Locked Assets from Drive
        run: |
          mkdir -p source_videos asset_zips assets/artifacts/file_generation/ttl=63d/output/vo_v4_pro_satire_deep_104x
          gdown --folder https://drive.google.com/drive/folders/1-jyMzwO5n-OSI0yxAbu5N4OkbHLT4Ci5 -O source_videos --remaining-ok || true
          gdown --id 1rZzeSa3HbBOLkH88zmhhr_4J7tgGWSnX -O master_render_pipeline_v4.py
          python3 - << 'EOF'
          import os, glob, zipfile, subprocess
          zips = {
              "KAGGLE_01A.zip": "15ZP-a9xqVkPLa6BOQr2RI22TTIG4bGUT",
              "KAGGLE_01B.zip": "1phYa0R6IsTqp4QU9Qvn4VJbYd5m_Hlk6",
              "KAGGLE_02.zip":  "1tn3tSy-8gxq0im-WzAJnt3Qh5VEYEcz3",
              "KAGGLE_03.zip":  "1Lf9WBC1SiFQUMv3oZhez5EqOWrj9iDAb",
              "KAGGLE_04.zip":  "13zSJ7AicBQR_AN1LPfsj7RQ2j20T_QZl",
              "KAGGLE_05.zip":  "1JEWHm8RvcaqgpLXR_EVWN6k-qxpJMS63",
              "KAGGLE_06.zip":  "1i1Zi3EU-ZpERp_x0-jn6yXEJBc22Epc4",
              "KAGGLE_07.zip":  "1t_bP_DHqt8SVb4gvQs3MzTegU7LD_lUG",
              "KAGGLE_08.zip":  "1sIK3eY9Qh7gPN6gv4jpTW-xKf_u-0-7t",
              "KAGGLE_09.zip":  "1g31cqSJErAekSgEpFAsevxx4V6MA81qq",
          }
          for name, fid in zips.items():
              zp = os.path.join("asset_zips", name)
              subprocess.run(["gdown", "--id", fid, "-O", zp], check=True)
              with zipfile.ZipFile(zp, "r") as zf:
                  zf.extractall("assets")
          vo_dir = "assets/artifacts/file_generation/ttl=63d/output/vo_v4_pro_satire_deep_104x"
          for mp3 in sorted(glob.glob("assets/vo_v4/*.mp3")):
              wav = os.path.join(vo_dir, os.path.basename(mp3).replace(".mp3", ".wav"))
              subprocess.run(["ffmpeg", "-y", "-i", mp3, "-ar", "48000", "-ac", "2", wav],
                             check=True, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
          EOF

      - name: Render Chapter Shard ${{ matrix.shard }}
        run: |
          FLAG=""
          if [ "${{ github.event.inputs.render_4k }}" = "true" ]; then
            FLAG="--4k"
          fi
          python3 master_render_pipeline_v4.py \
            --source-videos-dir source_videos \
            --assets-root assets \
            --out-dir render_out \
            --shard ${{ matrix.shard }} $FLAG

      - name: Upload Shard Artifact
        uses: actions/upload-artifact@v4
        with:
          name: shard-${{ matrix.shard }}
          path: render_out/shards/SHARD_*.mp4

  assemble-master:
    needs: render-shards
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          path: all_shards

      - name: Concatenate Final 19m04s Master MP4
        run: |
          sudo apt-get update -qq && sudo apt-get install -y -qq ffmpeg
          ls all_shards/shard-*/SHARD_*.mp4 | sort | sed "s/^/file '/;s/$/'/" > concat.txt
          ffmpeg -y -f concat -safe 0 -i concat.txt -c copy FINAL_MASTER_KANNADA_CRINGE_VS_CONTENT_v4.mp4

      - name: Upload Final Master Film
        uses: actions/upload-artifact@v4
        with:
          name: FINAL_MASTER_FILM_v4
          path: FINAL_MASTER_KANNADA_CRINGE_VS_CONTENT_v4.mp4
