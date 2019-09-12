# Adding Campaigns and Coupons
***
**Save campaign and coupon details** <br>
<img src="https://i.ibb.co/SxqrBzf/Screenshot-85.png" alt="Screenshot-85" border="0"> <br>

**Authorization** - _Admin token_ <br>
**GET** `/api/v2/plugins/{PackageID}/custom-tables/Campaign/rows` <br>
***
**POST** `/api/v2/plugins/{PackageID}/custom-tables/Campaign/rows` <br> 

**Save Campaign details to Campaign Custom Table** <br>
**Request Body** <br>
`$campaign_details = array('CampaignName' => $campaign_name, 'LastUpdated' => $dates);` <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Campaign/rows';` <br>
`$result =  callAPI("POST",$admin_token['access_token'], $url, $campaign_details);` <br>
**Get the generated campaign ID** <br>
`$campaign_id =  $result['Id'];`<br>
**Save the coupon details to Coupon Custom Table** <br>
`$coupon_details = array('CouponCode' => $coupon_code, 'isLimited' => $isLimited, 'isEnabled' => $isEnabled, 'MaxRedeem' => $max_redeem,  'Quantity'=> '0','DiscountValue' => $discount_value,'CampaignId'=> $campaign_id);` <br>
**3. Save the Coupon details along with the fetched campaign ID** <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Coupon/rows';`<br>
`$result =  callAPI("POST",$admin_token['access_token'], $url, $coupon_details);`<br>

# Deleting Campaigns / Coupons
**DELETE**  `'/api/v2/plugins/{PackageID}/custom-tables/Coupon/rows/{couponid}` <br>
***

**Query for the coupon ID with parameter of campaign ID** <br>
`$coupon_details = array(array('Name' => 'CampaignId', 'Value' => $campaign_id));` <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Coupon';` <br>
`$couponDetails =  callAPI("POST", $admin_token['access_token'], $url, $coupon_details);` <br>
`$couponid = $couponDetails['Records'][0]['Id'];` <br>
**Delete Coupon and Campaign with parameter of each ID.** <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Coupon/rows/'.$couponid;` <br>
`$result =  callAPI("DELETE",$admin_token['access_token'], $url);` <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Campaign/rows/'.$campaign_id;` <br>
`$result =  callAPI("DELETE",$admin_token['access_token'], $url);` <br>


# Editing Campaign / Coupons 
**Authorization** - _Admin token_ <br>
**PUT** `'/api/v2/plugins/{PackageID}/custom-tables/Coupon/rows/{couponid}` <br>
***
 `$coupon_details = array('CouponCode' => $coupon_code, 'isLimited' => $isLimited, 'isEnabled' => $isEnabled, 'MaxRedeem' => $max_redeem,  'DiscountValue' => $discount_value);` <br>
`$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Coupon/rows/'. $coupon_id;`<br>
`$result =  callAPI("PUT",$admin_token['access_token'], $url, $coupon_details);`<br>
`error_log(json_encode($result));`<br>

 `$campaign_details = array('CampaignName' => $campaign_name);`<br>
 `$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Campaign/rows/'. $campaign_id;`<br>
 `$result =  callAPI("PUT",$admin_token['access_token'], $url, $campaign_details);`<br>

# Searching Coupon

***
**Authorization** - _Admin token_ <br>
**POST** `'/api/v2/plugins/{PackageID}/custom-tables/Coupon/rows/{couponid}` <br>
` $coupon_details = array(array('Name' => 'Id', 'Value' => $coupon_id));` <br>
 `$url =  $baseUrl . '/api/v2/plugins/'. getPackageID() .'/custom-tables/Coupon';` <br>
 `$couponDetails =  callAPI("POST", $admin_token['access_token'], $url, $coupon_details)`; <br>