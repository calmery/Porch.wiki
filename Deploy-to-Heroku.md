```
$ heroku login
Enter your Heroku credentials:
Email: example@example.com
Password: ************
Two-factor code: ******
Logged in as example@example.com

$ heroku container:login
Login Succeeded
```

```
$ git clone https://github.com/calmery/Porch.git
Cloning into 'Porch'...
remote: Counting objects: 381, done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 381 (delta 1), reused 5 (delta 1), pack-reused 373
Receiving objects: 100% (381/381), 508.61 KiB | 519.00 KiB/s, done.
Resolving deltas: 100% (150/150), done.

$ cd Porch
```

```
$ heroku create
Creating app... done, ⬢ fierce-brook-69803
https://fierce-brook-69803.herokuapp.com/ | https://git.heroku.com/fierce-brook-69803.git
```

```
$ heroku addons:create heroku-redis:hobby-dev
Creating heroku-redis:hobby-dev on ⬢ fierce-brook-69803... free
Your add-on should be available in a few minutes.
! WARNING: Data stored in hobby plans on Heroku Redis are not persisted.
redis-rigid-53441 is being created in the background. The app will restart when complete...
Use heroku addons:info redis-rigid-53441 to check creation progress
Use heroku addons:docs heroku-redis to view documentation

$ heroku config --app fierce-brook-69803
=== fierce-brook-69803 Config Vars
REDIS_URL: redis://h:p7c8549afd13d8cf58cda1728996ba3c1f2b4d19c149262d7873e8396b9da2956@ec2-35-168-128-198.compute-1.amazonaws.com:5956
```

```
$ heroku config:set \
PORCH_EMAIL=no-reply@example.com \
PORCH_EMAIL_PASSWORD=password \
PORCH_HOST=fierce-brook-69803.herokuapp.com \
PORCH_REDIS_HOST=ec2-35-168-128-198.compute-1.amazonaws.com \
PORCH_REDIS_PASSWORD=p7c8549afd13d8cf58cda1728996ba3c1f2b4d19c149262d7873e8396b9da2956 \
PORCH_REDIS_PORT=59569
Setting PORCH_EMAIL, PORCH_EMAIL_PASSWORD, PORCH_HOST, PORCH_REDIS_HOST, PORCH_REDIS_PASSWORD, PORCH_REDIS_PORT and restarting ⬢ fierce-brook-69803... done, v4
PORCH_EMAIL:          no-reply@example.com
PORCH_EMAIL_PASSWORD: password
PORCH_HOST:           fierce-brook-69803.herokuapp.com
PORCH_REDIS_HOST:     ec2-35-168-128-198.compute-1.amazonaws.com
PORCH_REDIS_PASSWORD: p7c8549afd13d8cf58cda1728996ba3c1f2b4d19c149262d7873e8396b9da2956
PORCH_REDIS_PORT:     59569
```

```
$ heroku container:push web
=== Building web (/Users/calmery/Porch/Dockerfile)
Sending build context to Docker daemon  543.7kB
Step 1/6 : FROM node:9.4.0
 ---> c888d933885c
Step 2/6 : COPY . /home/node/
 ---> Using cache
 ---> 8d3372b04e8e
Step 3/6 : WORKDIR /home/node
 ---> Using cache
 ---> 1a231d582e00
Step 4/6 : RUN npm i && npm run build
 ---> Using cache
 ---> 4870054ad1da
Step 5/6 : EXPOSE 3000
 ---> Using cache
 ---> 03af944543fc
Step 6/6 : CMD npm start
 ---> Using cache
 ---> 6973d69bcbf1
Successfully built 6973d69bcbf1
Successfully tagged registry.heroku.com/fierce-brook-69803/web:latest
=== Pushing web (/Users/calmery/Porch/Dockerfile)
The push refers to repository [registry.heroku.com/fierce-brook-69803/web]
028f1436fb75: Mounted from porchjp/web
bf7a4d3d9503: Mounted from porchjp/web
cbe2c090ad21: Mounted from porchjp/web
818281c5d4fb: Mounted from porchjp/web
50599c766115: Mounted from porchjp/web
d4141af68ac4: Mounted from porchjp/web
8fe6d5dcea45: Mounted from porchjp/web
06b8d020c11b: Mounted from porchjp/web
b9914afd042f: Mounted from porchjp/web
4bcdffd70da2: Mounted from porchjp/web
latest: digest: sha256:dc57b9061fa5192f062c7fb33a015b57e7f52df9fd433423b6443e3ae116bba0 size: 2429
```

```
$ heroku open

$ heroku destroy
 ▸    WARNING: This will delete ⬢ fierce-brook-69803 including all add-ons.
 ▸    To proceed, type fierce-brook-69803 or re-run this command with --confirm fierce-brook-69803

> fierce-brook-69803
Destroying ⬢ fierce-brook-69803 (including all add-ons)... done
```
