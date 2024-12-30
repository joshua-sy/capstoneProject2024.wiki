1. Create an account using fly.io. Note, you may need to enter credit card details to use fly.io as it is a pay as you go service. However at the time of writing this, if the bill is less than $5, fly.io will waive it. https://community.fly.io/t/free-tier-is-dead/20651/6 

2. Install fly.io command line flyctl. Setup guide can be found here: https://fly.io/docs/flyctl/install/

3. Go into the api folder

```
cd api
```

4. Run the fly launch command line and specify the docker file path under the api folder. Fly.io will use the docker file to deploy and run the dotnet backend application. It should create a fly.toml file, a configuration file for fly.io. 

```
fly launch --dockerfile Dockerfile
```

5. Run fly deploy to deploy the application. Use the fly deploy command if you make changes to the backend or docker file so that these changes can be applied to the deployed application. 

```
fly deploy
```


