# Spikes

Small Python scripts that measured Muse's APIs before Core was built: tool calling with Wonder, Spark reading a poster, SAM 3.1 on images and video, realtime transcription, computer use, and a Baseten watcher. They shaped the latency budgets in [ARCHITECTURE.md](../ARCHITECTURE.md).

```bash
cd spikes && ./run_auren.sh      # reads MODEL_API_KEY from ../.env and writes results-<time>.txt
```

`inputs/` holds a synthetic poster and a recorded command used by the vision and voice spikes.
