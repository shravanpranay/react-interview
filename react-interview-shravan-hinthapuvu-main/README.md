# React Shopping Cart

## You are building a basic shopping cart
### The shopping cart must have the following functionality

1. Display the products in a list. Include "product name", "quantity", and "total price" for each item
  1a. Note that quantity is how many of each product they have added to their cart.
  1b. Note that price listed is PER ITEM, not for the whole quantity.
2. Allow the user to increase and decrease the quantity of each item
3. Display the "Grand Total" (total for all items) on the bottom
4. Use flexbox or CSS grid to give the cart some basic styling. Each product should be listed in a
   row with clean divides between each item, and between the item list and the totals.

Note: The grand total & the total price of each item should recalculate as user increases/decreases quantity

### NOTE: Open index.html for code

Sample React Code
```jsx
const ShoppingCart = React.createClass({
  render: function() {
    return <div>I am a Shopping Cart</div>;
  }
});

ReactDOM.render(
  <ShoppingCart data={ data } />,
  document.getElementById('app')
);
```
