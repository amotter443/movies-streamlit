# movies-streamlit
>Creating a Streamlit single-paged app version of my Letterboxd personal data analysis project

In 2021 I set out on a project to leverage my movie data on Letterboxd to perform analytics and gather insights. Each year since I have slightly modified or expanded on the code base, and 2023 was no exception. If you're interested in more information about the initial project and its methodology, please check out my [LinkedIn article](https://www.linkedin.com/pulse/how-i-used-machine-learning-quantify-my-movie-obsession-alex-motter) and its [follow-up](https://www.linkedin.com/pulse/using-personal-analytics-determine-my-most-watched-actors-alex-motter/) expanding the credits on the film.

The first iteration of the project displayed the final result of the scripts in a PowerBI dashboard. With Streamlit's acquisition by Snowflake and its overall ease of web deployment, I built this repo in order to enable a Streamlit version of the results page


Project Execution Steps
------------------------
- Complete all the required steps/code execution in [previous movie repo](https://github.com/amotter443/movies)
- Register for a free MongoDB Atlas account
- Create a MongoDB cluster and a 'letterboxd' database
- In the Network Access section of MongoDB, allow [Streamlit Community Cloud IP Addresses](https://docs.streamlit.io/deploy/streamlit-community-cloud/status#ip-addresses) to avoid allowing 0.0.0.0 cluster access
- Execute the `mongodb_create.py` to write user data to MongoDB via PyMongo
- Modify and configure `web_movie_viz.py` (Change the title to your name, add in any date modifications based on when you joined Letterboxd, etc.)
- For local runs, create `secrets.toml` in this repository's root:

  ```toml
  [mongodb]
  username = "..."
  password = "..."
  cluster_host = "cluster.example.mongodb.net"
  ```

  `cluster_host` is the full Atlas SRV host shown in the Atlas connection
  dialog, without `mongodb+srv://` or a trailing slash.
- For Streamlit Community Cloud, open the app's settings, choose **Secrets**,
  and enter top-level values:

  ```toml
  username = "..."
  password = "..."
  cluster_host = "cluster.example.mongodb.net"
  ```

- Commit and push `web_movie_viz.py`, `README.md`, and the other app files.
  Do not commit `secrets.toml`; keep credentials only in the local file or
  Streamlit Cloud secrets.
- In Streamlit Community Cloud, reboot/redeploy the app and watch the logs
  for startup errors. Confirm the app loads collections and renders the page.


Helpful Resources
--------
- [Setting up a MongoDB Cluster/Database](https://www.mongodb.com/basics/create-database)
- [PyMongo Starter Guide](https://www.w3schools.com/python/python_mongodb_getstarted.asp)
- [Streamlit Community Cloud IP Addresses](https://docs.streamlit.io/deploy/streamlit-community-cloud/status#ip-addresses)
- [Streamlit MongoDB Integration ](https://docs.streamlit.io/knowledge-base/tutorials/databases/mongodb)
