## Populate your `pelican` executable file:

Since the rollout of `invoke` by some Python developer, many development environments were impeded and hindered because `pelican` executable is now gone.  We need to put that back in for rapid-prototyping:

Add an executable file in the `pelican/pelican` directory (ya, the executable will be `pelican/pelican/pelican`).
```bash
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import re
import sys
import logging
from pelican.__main__ import main
if __name__ == "__main__":
    sys.argv[0] = re.sub(r"(-script\.pyw|\.exe)?$", "", sys.argv[0])
    sys.exit(main())

```
