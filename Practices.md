airflow practices
--

- use modules: https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/modules_management.html#modules-management

```
<DIRECTORY ON PYTHONPATH>
| .airflowignore  -- only needed in ``dags`` folder, see below
| -- my_company
              | __init__.py
              | common_package
              |              |  __init__.py
              |              | common_module.py
              |              | subpackage
              |                         | __init__.py
              |                         | subpackaged_util_module.py
              |
              | my_custom_dags
                              | __init__.py
                              | my_dag1.py
                              | my_dag2.py
                              | base_dag.py
```

- Add `__init__.py` in package folders

- Avoiding the pitfalls of top-level DAG code: https://medium.com/apache-airflow/avoiding-the-pitfalls-of-top-level-dag-code-fa480d9e75c6
> Because of this, top-level code that makes requests to external systems, like an API or a database, or makes function calls outside of your tasks, can cause performance issues since these requests and connections are being made at least every 30 seconds rather than only when the DAG is scheduled to run. This can stress both your Airflow infrastructure and the system you’re querying from.

Also read https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html#top-level-python-code
