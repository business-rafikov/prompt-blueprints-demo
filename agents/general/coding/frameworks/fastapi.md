# FastAPI

The rules in `coding/python` apply too. **MUST:** follow the [documentation](https://fastapi.tiangolo.com/), above all *Bigger Applications*.

- `APIRouter` per subject, Pydantic models for input **and** output (`response_model` or return type), so that no internal fields get out.
- Dependencies with `Annotated[…, Depends(…)]` for login, rights and database sessions. Start and end with `lifespan`, not `on_event`.
- `async def` only if everything inside waits without blocking; otherwise `def`.
