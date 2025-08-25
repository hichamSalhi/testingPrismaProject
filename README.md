# testingPrismaProject
## Prisma commands :
### Make sure you have nodeJs in your machine
1. 
    ```
    npm i @prisma/client
    ```
2. 
    ```
    npm i -D prisma
    ```
3.  It's for creating prisma folder with schema.prisma in it.
    ```
    npx init prisma
    ```
4. 
    ```
    npx prisma migrate dev --name init
    ```
5. 
    You should remove the output from schema.prisma and the default output
    ```
    npx prisma generate
    ```

6. 
    ```
    node index.js
    ```
7. 
    It will open the data visualizor
    ```
    npx prisma studio 
    ```