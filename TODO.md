###Kinvey configuration
1. Products
1. Users
1. Orders

###Data service - all XHRs to Kinvey

###UI
 1. Static interface
 1. Templates 
  + product additional info template
  + order template
  + product home template
  + user profile template
  
###Controllers
 1. User controller
* login 
* logout 
* get and set user-specific data(cart, user info etc.) 
* send orders
* admin panel? - add/remove products, manage orders
 1.  Product controller 
* display products by category, price, etc., 
* pagination

###Routing
 * #/home, #/ => #/products?pageSize - display paginated products
 * #/cart => current user cart
 * #/orders => current user orders
 * #/products/:id => product info by id
 * #/products/:category => products by category name
 * #/search/:productName => search by product name
 * #/checkout => place order page

###Others
 * SystemJS intergration