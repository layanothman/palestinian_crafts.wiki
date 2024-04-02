
The "Project Library" feature serves as a central hub within the Palestinian Crafts platform, encompassing both products and projects to cater to the diverse needs of craftsmen and customers alike.

### Products:
Craftsmen have the ability to showcase their unique creations and merchandise through the platform's product listings. These products are distinct items available for sale, ranging from handcrafted artifacts to artisanal goods. Customers can browse the product library, search by product name or craftsman, and utilize various filters such as craft type, material, and price range to discover items that align with their preferences.

### Functions:

**Add Product**
Craftsmen can add new products to the platform, providing details such as product name, description, price, quantity available, category, and images.
`http://localhost:3004/addProduct`

**Edit Product**
Craftsmen can modify the details of existing products, such as updating the product name, description, price, quantity available, category, and images.
`http://localhost:3004/updateProduct`

**Delete Product**
Craftsmen can remove products from the platform that are no longer available for purchase or that they wish to discontinue.
`http://localhost:3004/deleteProduct`

**List Products**
Customers and Craftsmen can view a comprehensive list of all available products on the platform.
`http://localhost:3004/product`

**Search for Products**
Customers can search for specific products based on keywords, such as product name or craftsman name.
`http://localhost:3004/product/search?searchType=product&searchTerm=clothing`
`http://localhost:3004/product/search?searchType=craftsman&searchTerm=Deema Hamoudeh`

**Filter Products**
Customers can filter the list of products based on various criteria, including craft, type, material, and price range.
`http://localhost:3004/product/filter?minPrice=10&maxPrice=110`

**Purchase Product**
Customers can add products to their cart and complete the purchase process to buy craft items directly from craftsmen.
`http://localhost:3004/buyProduct`
### Projects:
In addition to products, the platform hosts an extensive collection of craft projects curated by craftsmen. Unlike products, projects may or may not be intended for sale; instead, they serve as sources of inspiration, collaborative endeavors, or instructional guides within the crafting community. Craftsmen have the option to share their projects with others, fostering creativity and collaboration across the platform. Users can explore the project library, search by project name or craftsman, and utilize filters such as craft, type, material, group size, and status (finished or ongoing) to find projects that suit their interests and skill levels.

### Functions:
**Create Project**
Craftsmen can initiate new crafting projects, outlining project details, objectives, requirements, and timelines.
`http://localhost:3004/addProduct`

Edit Project
Craftsmen can modify the details of existing projects, including updating project descriptions, adjusting timelines, adding or removing collaborators, and revising project objectives.
`http://localhost:3004/updateProject`

Delete Project
Craftsmen can remove projects from the platform that are no longer active or relevant.
`http://localhost:3004/deleteProject`

List Projects
Customers can explore a curated list of available crafting projects on the platform, categorized by craft type, skill level, and project status.
`http://localhost:3004/project`

Search for Projects
Customers can search for specific projects based on keywords, such as project name or craftsman name.
`http://localhost:3004/project/search?searchType=projectOwner&searchTerm=Deema Hamoudeh`
`http://localhost:3004/project/search?searchType=projectName&searchTerm=embroidery`

**Filter Projects**
Customers can filter the list of projects based on various criteria, including craft, type, material, group size, and status.
`http://localhost:3004/project/filter?group_size=10`
`http://localhost:3004/project/filter?type=fabric`
`http://localhost:3004/project/filter?crafts=embroidery`

