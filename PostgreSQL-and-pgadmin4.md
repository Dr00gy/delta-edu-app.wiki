### SQL scripts (and Assignments) in Supplements package.

Problems with pgadmin4? Try recreating venv.

Delete the usr/pgadmin4 venv and run: \
`python3 -m venv /usr/pgadmin4/venv`

Then source it and run: \
`pip install pgadmin4`

Change owner of directory: \
`sudo chown -R user:user /usr/pgadmin4/venv`