Express
Express: Express is Fast, Unopinionated, Minimalist web framework for Node.js
Creating Express Server with TypeScript

Resource: https://expressjs.com/en/starter/installing.html
1.	Open any folder in cmd and run the command – npm init -y
2.	Now create gitignore file and write node_modules inside the file
3.	Now install typescript following the commands- npm i -D typescript(install typescript) and npm i -g typescript(install globally) (D for dev dependency, it mean its only use in development no need in production).
4.	Now install express following the commands -  npm i express(here not use D because its use as a main dependency in production server).
5.	Now run tsc –init(for configure typescript).
6.	Now inside tsconfig.json file we have to change rootDir like -   "rootDir": "./src/". By defauault no src folder are there we need to create src folder under the main folder. The src folder store all ts file.
 
7.	Now again inside tsconfig.json file we have to change outDir like -   "rootDir": "./dist/". By defauault no dist folder are there we need to create dist folder under the main folder. The folder store all js file.
 
8.	Now inside src folder we have to create one folder name app and also create two file one is name app.ts and another is server.ts(app-all necessary operation core are store here, app-file-initialize, entry point of app folder, server-listen and start server, entry point).
Now copy below code from documentation 
9.	 

10.	If show this type of error please install the commads- npm i –save-dev @types/express
11.	Now define type for app as Application and req as Request and res as Response but when select type please check carefully it must be express. Like below image  
12.	Now if you check dist folder it is showing empty. Now run tsc then check again the dist folder and you will see two js file.
13.	Now you can check run the command - node ./dist/app.js  
14.	Now if you go your browser and check using the url - http://localhost:3000/ you will see Hello world.
15.	Now go to app.ts file and export app like --  export default app -- and also copy the listen and port code like -- app.listen(port, () => {console.log(`Example app listening on port ${port}`)}), const port = 3000, and pest it in server.ts file and also configure the server.ts file.
16.	Now in server.ts file write code like the image below 
17.	Now run – tsc 
18.	Now again you can check using the command --- node ./dist/server.js 
19.	Now run  tsc -w (ts) and run npm i -D nodemon ---- npm i -g nodemon--(js)  (Is is not possible to update server every time that is why we run the command so that typescript compailar always watch code, when update anything it will compile and update automatically).  
20.	We can make a script for run the file like the image. After writing the scrip the command is ----- npm start ---  like second image (you can also write dev against start, if wite dev the run command is npm run dev)  

