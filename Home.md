Welcome to the LSB-businesslogic wiki!

# Business Logic Layer

This layer receives requests from the UI layer and it gets data from the storage layer and processes it to send results back. This layer that is responsible for all kinds of data manipulations.

## Endpoints

### **GET/blogic/login/{personId}**

https://fathomless-beyond-31009.herokuapp.com/introsde/blogic/login/1

**Description**

Inside this service all the information of the user (personal info + currentHealth + currentGoal) are arranged in a way that will help the client on reading all the information.

**Content type**

APPLICATION_JSON

**Response example**

`{"personInfo": {`
    `"measure": {`
        `"height": 174,`
        `"weight": 90,`
        `"wtime": "",`
        `"hrate": "",`
        `"steps": "",`
        `"sleep": ""`
    `},`
    `"picture_url": "https://pixabay.com/get/ee37b80e2ff71c2ad65a5854e7454595e472e2c818b5194492f4c278a3ef_640.jpg",`
    `"email": "alessio.spallino@gmail.com",`
    `"name": "Alessio",`
    `"birthdate": "06/08/1993 10:00:00",`
    `"lastname": "SpallinoFFFFFFFFF",`
    `"idPerson": 1,`
    `"goal": {`
        `"weightg": "",`
        `"hrateg": "",`
        `"sleepg": "",`
        `"stepsg": 7000,`
        `"wtimeg": ""`
    `}`
`}}`




### **GET/blogic/recipe**

https://fathomless-beyond-31009.herokuapp.com/introsde/blogic/recipe

**Description**

Inside this service the two recipe (lunch recipe + dinner recipe) are arranged in a way that will help the client on reading all the information.

**Content type**

APPLICATION_JSON

**Response example**

`{"recipe": {`
    `"dinnerRecipe": {`
        `"image": "https://www.edamam.com/web-img/322/3227e94ff866e9be45023b077fe56f7b.jpg",`
        `"label": "Poached Egg with Sauteed Spinach for Two",`
        `"url": "http://ruhlman.com/2011/02/egg-poaching/"`
    `},`
    `"lunchRecipe": {`
        `"image": "https://www.edamam.com/web-img/d94/d94eca4786dd174083c921a4f667c8e5.jpg",`
        `"label": "Pasta Carbonara",`
        `"url": "http://norecipes.com/recipe/spaghetti-carbonara-recipe"`
    `}`
`}}`