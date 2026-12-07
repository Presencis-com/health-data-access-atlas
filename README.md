# Global Health Data Access & Secondary-Use AI Gateway Atlas

Compare research data access, medical device evidence, and privacy rules across 11 primary-source-cited jurisdictions (EHDS, Findata, GDNG/BfArM, Health Data Hub, NHS England SDE, MHRA, FDA, HIPAA, Health Canada, TGA, and Hong Kong).

Each row cites official primary sources. The atlas contains regulatory summaries, links, and a 100% synthetic dataset inclusivity JSON Schema example — **zero real patient data**.

- [Atlas for readers](ATLAS.md)
- [Source JSON](data/gateways.json)
- [Generated CSV](data/gateways.csv)

The `route_type` field distinguishes research access, device evidence, and privacy rules. `true` flags describe the named route; `false` flags mean the cited route has no general requirement of that kind (dataset owners and applicable laws can impose separate conditions). Lists in the CSV are JSON arrays and flags are `true` or `false`. Parquet uses native list and boolean types.

## Build and verify

Node.js 22 and Python with the pinned PyArrow dependency are used to generate the files. The dataset and explorer read local snapshots.

```sh
python3 -m pip install -r requirements.txt
node scripts/build-atlas.mjs
python3 scripts/build-parquet.py data/gateways.json /path/to/data/train-00000-of-00001.parquet
unshare -c -p -f --mount-proc node --test test/atlas.test.mjs
unshare -c -p -f --mount-proc python3 tests/verify_atlas.py /path/to/data/train-00000-of-00001.parquet
```

The Python check accepts `--dump-text` with an output path to inspect decoded Parquet rows, schema, and metadata.

## Related Links

- [Interactive Explorer (Hugging Face Space)](https://huggingface.co/spaces/presencis/health-data-access-explorer)
- [Parquet Dataset (Hugging Face)](https://huggingface.co/datasets/presencis/health-data-access-atlas)
- [Presencis Ltd — Studio & Product Houses](https://presencis.com/studio/) · [Good Actor Charter](https://presencis.com/charter/)
