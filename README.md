# Experiment 19: Development of a MERN Stack To-Do List Application with CRUD Operations and User Authentication

Source: CSA4604_Lab_Observations_Exp_10-19.pdf.

## Run

```sh
cd server
npm install
# Copy .env.example to .env and replace JWT_SECRET with your own random value
npm start
# In a second terminal, from the project root:
cd client
npm install
npm run dev
```

## Notes
MongoDB must run locally. Register, log in, add tasks, toggle completion, delete and logout. PDF UI does not include a text-edit control, although backend supports update. Original code preserved; intended for local lab practice only.

Package versions and scaffolding are added for reproducibility; npm install generates the lockfile. Use only permitted resources in an assessment.
