# The DR check passed. Can we recover checkout?

A team has a tested failover path, a named incident lead and a current contact list. It lost access to the key needed to read the backup. Can a readiness check still pass?

Try the exercise below before reading the decision. It uses two local files and Python 3. No database or backup access is needed. The service and scores are fictional.

## Reproduce the blind spot

From the repository root, run this in a POSIX shell. The temporary directory keeps both reports separate from your own evidence.

```sh
work=$(mktemp -d)
python3 tools/dr_readiness_score.py examples/readiness.json \
  --threshold 15 --output "$work/baseline.md"
python3 - "$work/blocked.json" <<'PY'
import json
import sys
from pathlib import Path

sample = json.loads(Path("examples/readiness.json").read_text())
controls = sample["controls"]
for name in controls:
    controls[name] = 2
controls["restore_path"] = 0
Path(sys.argv[1]).write_text(json.dumps(sample))
PY
python3 tools/dr_readiness_score.py "$work/blocked.json" \
  --threshold 15 --output "$work/blocked.md"
cat "$work/blocked.md"
```

The [sample](../examples/readiness.json) scores **16/20**. The second report scores **18/20** and the command exits successfully. Nine controls have evidence, but the one operation this scenario requires has none. Even raising the threshold to 18 would let it pass.

## Make the missing decision explicit

Suppose a faulty application wrote invalid totals to the primary and the same changes reached every replica. Moving traffic to a replica would expose the same totals. This exercise requires a restore to a point before the faulty writes.

Use the score to plan work across the service. Then apply a separate decision to this particular drill.

| Question | Evidence for this exercise | Decision if missing |
|---|---|---|
| Can the recovery role read the selected backup? | An isolated restore log tied to the backup ID and recovery role | Stop. Escalate to the backup owner and retain the failed attempt. |
| Is the recovered point usable? | An independently recorded good order is intact and the first known corrupt update is absent | Keep writes closed. Reassess the target and affected interval. |
| Can checkout resume? | Reconciled charges, a clean test purchase and sign-off from the business validator | Keep checkout restricted and name the owner of the next check. |

Record the first failed condition even if the remaining checks cannot run. Give those checks the status **unverified**. A percentage cannot tell the next operator where the drill stopped.

## What to put in the handover

> 09:12 UTC, isolated restore from fixture B7 stopped before data replay. The recovery role could not read the backup. No recovery point verified. Checkout remains closed in the exercise. The backup owner will verify approved key access and repeat the restore at 09:30 UTC.

Keep key material out of the report. When access is restored, repeat the exercise with the intended recovery identity. A successful administrator test alone leaves the original failure unresolved.

Use the [drill report](../templates/dr-drill-report.md) for the repeat attempt. Once you can read the restored data, [check the orders against an independent ledger](verify-orders-after-postgresql-restore.md). The [SteadyOps recovery runbook](https://steadyops.best/articles/ha-dr-runbooks/) covers how to coordinate the full exercise.
