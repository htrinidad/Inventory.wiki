Welcome to the Inventory wiki!

This small web application uses Entity Framework. I used the code first approach to create a database with some initial values

I am making the following assumptions:

    All sales are finals No Returns are accepted
    We are placing only one item per order
    We are increasing the inventory creating an Order
    We are decreasing the inventory performing a Sale
    We are not tracking Costs
    We are not modifying Orders
    We are not performing any type of search
    The on-had is calculated by adding all the inventory orders' product quantity and subtracting all sales' product quantity
