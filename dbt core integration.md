While dbt is a largely SQL-based data pipelining tool, Panda Patrol is compatible through the recently released [dbt Python models](https://docs.getdbt.com/docs/build/python-models) and [dbt-fal](https://github.com/fal-ai/dbt-fal) which extends dbt's Python functionality. To use Panda Patrol with dbt, you will need to install dbt-fal and configure your dbt project to use it. Panda Patrols can then be used in the same manner as the other data pipeline tools. See [examples/dbt_pipeline](https://github.com/aivanzhang/panda_patrol/tree/main/examples/dbt_pipeline#integrate-panda-patrols-with-dbt) to see a complete dbt example.

# Monitoring dbt tests
You may already be using dbt tests. To continuously monitor these tests, you can use the following bash command in your root dbt project directory:
```bash
python -m panda_patrol.dbt
```
This will start monitoring the `target/run_results.json` for changes and test results. This command polls at 5 second intervals for changes to the file. These changes are then surfaced in the Panda Patrol UI. The patrol group is the name of the view and the patrol name is in the following format: `{column_name}.{test_name}`.

>❗IMPORTANT\
> Panda Patrol does not currently support dbt cloud.
