# CS336 Spring 2026 Assignment 3: Scaling

## ⚠️ Note on Authorship & Usage

Coding assignments are mostly written by hand, with the exception of some boilerplate code and plotting code. Most non-coding work is written by hand, except for some. Most assignments are complete except for the ones that require a **B200** GPU. AI was used to consult on questions or approaches.

**Status for this assignment:** Plan is laid out, but the actual scaling law is not verified due to B200 constraints.

Please **do not** use this repo to copy/paste assignment solutions. If you're interested in discussing the assignment, or AI in general, feel free to reach out at virtualmorale@gmail.com.

For a full description of the assignment, see the assignment handout at
[cs336_assignment3_scaling.pdf](./cs336_assignment3_scaling.pdf).

If you see any issues with the assignment handout or code, please feel free to
raise a GitHub issue or open a pull request with a fix.

## For students

Install uv

```sh
uv sync
```

Set `A3_API_KEY` to your 8-digit student ID:

```sh
export A3_API_KEY=06123456
```

The hosted training API is available at:

```text
http://hyperturing.stanford.edu:8000
```

Click here for the [docs](http://hyperturing.stanford.edu:8000/docs) and [dashboard](http://hyperturing.stanford.edu:8000/dashboard).

See [`./examples/client_example.ipynb`](./examples/client_example.ipynb) for an
example of submitting and inspecting training runs.

## For non-students

Install dependencies:

```sh
uv sync --extra server
```

To download tokenized data:

```sh
uv run modal run scripts/1_download_tokenized_data.py
```

To run training directly:

```sh
uv run cs336_scaling/training/run.py
```

To run the API and dispatcher, set:

```sh
DATABASE_URL_PROD="postgresql://..."
DATABASE_URL_DEV="postgresql://..."
INTERNAL_API_KEY="SOMEKEY"
```

Then run:

```sh
DB_ENV=prod uv run fastapi run &
DB_ENV=prod uv run dispatcher &
```
