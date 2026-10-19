1. **Remove hardcoded Client Secret**
   - In `src/aiodukeenergy/duke_auth.py`, remove the `_DE_CLIENT_SECRET` hardcoded value.
   - Update `AbstractDukeEnergyAuth` to accept `client_id` and `client_secret` via its constructor, and read from environment variables (`DUKE_ENERGY_CLIENT_ID`, `DUKE_ENERGY_CLIENT_SECRET`) if not provided.
   - Update `_exchange_for_duke_token` to raise an error if the client secret is missing.
   - Ensure optional parameters in `DukeEnergyAuth.__init__` and `AbstractDukeEnergyAuth.__init__` are keyword-only (`*`).

2. **Update Auth0Client to support client_id override**
   - In `src/aiodukeenergy/auth0.py`, add `client_id` as a keyword-only parameter to `Auth0Client.__init__`.
   - Read from `DUKE_ENERGY_AUTH0_CLIENT_ID` if not provided, and default to the existing `_CLIENT_ID`.
   - Update URL building and token payload to use `self._client_id` instead of `_CLIENT_ID`.

3. **Fix Tests**
   - Update `tests/test_init.py` to ensure `DUKE_ENERGY_CLIENT_SECRET` is present during tests (via an `autouse=True` fixture or setting `os.environ`).
   - Add a test case to ensure `DukeEnergyAuthError` is raised when the secret is missing.

4. **Complete Pre-commit Steps**
   - Execute pre-commit instructions to ensure proper testing, verification, review, and reflection are done.

5. **Submit Change**
   - Verify tests pass, format codebase, and submit PR to fix the security vulnerability.
