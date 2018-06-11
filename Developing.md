## Develop
To start developping for ux-tracking-backend
```bash
git clone https://github.com/inuits/ux-tracking-backend.git
cd ux-tracking-backend
python run.py
```

## Running tests
To run the tests, you should use pytest. The tests are included under `tests`
```
tests
├── es_options_test.py
├── __init__.py
├── integration
│   ├── action_test.py
│   ├── auth_test.py
│   ├── error_test.py
│   └── __init__.py 
└── integration_case.py
```

`es_options_test.py` is a unittest for our common/EsOptions class, which holds all the parameters for an 
ES call.

Everything under `integration` are basic integration tests.

Several options to run:
- Just run the tests
```
pytest # use -v for extra output
```

- Run with Coverage report
```
pytest --cov=.
```

- Run with Coverage report and create html of the result
```
pytest --cov=. --cov-report=html
```

### Test Coverage
```
Name                           Stmts   Miss  Cover
--------------------------------------------------
app/__init__.py                    0      0   100%
app/app.py                        22      0   100%
app/common/__init__.py             0      0   100%
app/common/es_options.py          50      0   100%
app/resources/__init__.py          0      0   100%
app/resources/actions.py          35      2    94%
app/resources/auth.py             20      0   100%
app/resources/errors.py           31      2    94%
app/resources/ux_resource.py      14      0   100%
--------------------------------------------------
TOTAL                            172      4    98%

```
