**Description** <br>

***
The Buyer receives a coupon code from the Marketplace Administrator <br>
The Buyer can apply this coupon code to their checkout Review Page to get a discount from their sub-total <br>
The Buyer can only apply one coupon at each checkout.<br>
The discount amount **will not affect the delivery cost**. <br>
Discount will be reflected in the Buyer's Purchase History Details and the Merchant's Order History Details <br>

<img src="https://i.ibb.co/wBdY7CK/Screenshot-78.png" alt="Screenshot-78" border="0">

**Delivery 1**
<img src="https://i.ibb.co/7zZnh8H/image-11.png" alt="image-11" border="0">
**Delivery 2.0**
<img src="https://i.ibb.co/YfQBXCz/image-10.png" alt="image-10" border="0">
The Buyer will be able to key in the admin given coupon code in the Checkout Review page <br>
Coupon input field will be above the "Total" field <br>

 PROMOCODE will be the input field watermark (i.e. will show PROMOCODE when there is no input) <br>
 **Max characters** for coupon is **10** <br>
 When "APPLY" is pressed, the input field is **validated** <br>
  If Coupon code does not exist in the list (i.e. wrong coupon code, coupon code deleted), the error **"Coupon code invalid"** will show  <br>

  If Coupon code has reached maximum number of redemptions (i.e. 200/200 for Limited coupons) OR redemption is set to "NO" (for Unlimited coupons), the error **"Coupon code expired"** will show <br>

  When coupon is applied, the Coupon Name will appear (e.g. couponFixed) in the Order Summary <br>

  Coupon amount will be deducted from the Sub Total and shown next to the Coupon Name (i.e. for percentage discounts it will calculate off of the subtotal, it will not be inclusive of Delivery Costs) <br>

Discounted amount should show the marketplace currency and symbol <br>

If there is no coupon applied, the Coupon name and the discount amount row will not show <br>
Buyer can only apply **one Coupon per checkout** <br>

If the Buyer is a Guest user (i.e. guest checkout), the PROMOCODE input field + button **will be hidden**.
There will be no validation of coupon use against Buyer user i.e. If Buyer starts a new checkout, they can use the same coupon again (if coupon is available and not fully redeemed).

***

<img src="https://i.ibb.co/jL826fx/Screenshot-79.png" alt="Screenshot-79" border="0">

(For limited coupons) Coupon will be considered **used upon successful checkout**. (i.e. On the successful transaction page) <br>
Used coupon will be reflected on the Admin's Coupon List page (e.g. 10/15 coupons redemption → 11/15 coupons redeemed)

***