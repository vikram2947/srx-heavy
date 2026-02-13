# srx-heavy

B2B vs B2C Logic Differences Analysis
Key Finding
The route path (b2b/create/adhoc vs create/adhoc) is NOT used to determine B2B vs B2C. Instead, the determination is made via:

$request->get('shipping_method') == Order::SHIPPING_METHOD_B2B (where SHIPPING_METHOD_B2B = 'B2B')
$request->isb2b flag set in CustomController::storeAdHoc() at line 1800
1. Order Creation (CustomController::storeAdHoc)
Location: app/Http/Controllers/v1/Orders/CustomController.php
B2B Detection:

Line 1800: $request->isb2b = $request->get('shipping_method') == Order::SHIPPING_METHOD_B2B;
B2B-Specific Logic:

Box Details Support (Line 10172-10176): B2B orders support box details via Order::updateBoxDetails()
Order Items Handling (OrderModel.php Line 169-170, 2972-2974): B2B orders serialize order_items differently for non-bulk orders
Shipping Method Storage (OrderModel.php Line 489-491): B2B orders store shipping_method = 'B2B' in orders table
International B2B-Specific:

Lines 2522-2583: International B2B orders (INTERNATIONAL_ORDER_TYPE_B2B, B2B_OCEAN_FCL, B2B_OCEAN_LCL) trigger:
CargoX quote jobs (CargoXQuoteOrderJob)
Heavy and Bulky Order Reports (HeavyAndBulkyOrderReport)
Special order tags ("International Air Cargo", "International Ocean Cargo", "FCL", "LCL", "Multiple Packages")
LUT number handling (CargoXLutSaveJob)
2. Serviceability Logic
Location: app/Http/Controllers/v1/Courier/ServiceabilityV2Controller.php
B2B Detection:

Line 50: $request->get('shipping_method') == 'B2B'
Line 165: Same check
B2B-Specific:

Line 54: Calls getB2bServiceableCouriers($request) instead of getServiceableCouriers($request)
Uses B2bServiceability class instead of Serviceability class
Location: app/Support/Serviceability/B2bServiceability.php
B2B-Only Class:

Entire class is B2B-specific
Uses different pipeline: SetRequiredData, GetServiceableCouriers, GetCourierRates, CalculateETD, CourierRecommendation
Uses B2bZoneStash and B2bZoneRatesStash instead of regular zone stashes
Returns 'is_b2b' => 1 in response (line 145)
Location: app/Support/Serviceability/Pipes/B2b/
B2B-Only Pipeline Classes:

SetRequiredData.php: Fetches orders with shipping_method = 'B2B' (line 48)
GetServiceableCouriers.php: Uses B2bZoneStash for zone lookups
GetCourierRates.php: Uses B2bZoneRatesStash and Weight::getB2bWeightCourierWise()
CalculateETD.php: B2B-specific ETD calculation
CourierRecommendation.php: B2B-specific courier recommendation logic
3. Weight Calculations
Location: app/helpers.php
B2B-Specific Functions:

Line 1748-1754: get_b2b_volumetric_divisor($courier_id) - Uses config('multichannel.b2b_volumetric_divisors')
Line 1757-1763: get_b2b_volumetric_multiplier($courier_id) - Uses config('multichannel.b2b_volumetric_multipliers')
B2C Uses:

get_volumetric_divisor($courier_id) - Uses config('multichannel.volumetric_divisors')
4. AWB Assignment
Location: app/Http/Controllers/v1/Courier/AssignAwbController.php
B2B Detection:

Line 4971: $Order->shipping_method == Order::SHIPPING_METHOD_B2B
Line 5528: Same check
B2B-Specific:

Line 4972: Calls getB2BServiceableCouriersFromNewServiceability() instead of regular serviceability
Line 5529: Calls getB2BRecommendedCouriersFromNewServiceability() instead of regular recommendation
Lines 5464-5508: Uses B2bServiceability pipeline for serviceability checks
5. Order Filtering/Queries
Location: app/Http/Controllers/v1/Orders/OrderController.php
B2B-Specific Filters:

Line 1836-1837: Filters orders where shipping_method = 'B2B'
Line 2385-2386: Same filter for processing orders
Line 3408-3409: Same filter for order listing
Line 3532-3533: Calls b2bOrderCount() for B2B order counts
Line 14175-14176: Same filter for bulk actions
B2C Filters:

Lines 1834, 2388, 3411: Filters where `shipping_method IN ['SR', 'SRE', 'HL', 'FBS']` (excludes B2B)
Location: app/Http/Controllers/v1/Reports/Admin/NonDeliveryReportController.php
B2B vs B2C Separation:

Line 269: B2B filter: `whereIn('orders.shipping_method', [Order::SHIPPING_METHOD_B2B])`
Line 273: B2C filter: `whereNotIn('orders.shipping_method', [Order::SHIPPING_METHOD_B2B])`
6. Shipment Data Display
Location: app/Transformers/v1/Admin/ShipmentTransformer.php
B2B-Specific:

Line 585: 'order_type' => $shipment->shipping_method == Order::SHIPPING_METHOD_B2B ? 'Business' : 'Customer'
Location: app/Http/Controllers/v1/Admin/ShipmentController.php
B2B-Specific:

Line 1739-1741: B2B orders show 'shipment_dimensions' => 'NA' (dimensions hidden)
Line 3852-3854: B2B orders display box info from `extra_info['boxes']`
7. Product/SKU Handling
Location: app/Http/Controllers/v1/Products/ProductController.php
B2B-Specific:

Line 1024-1026: B2B orders save box product details differently (HSN/SKU mapping)
8. Charge/Freight Calculations
Location: app/Transformers/v1/Account/ChargeTransformer.php
B2B Flag:

Line 344: 'is_b2b' => $AWB->shipping_method == Order::SHIPPING_METHOD_B2B ? true : false
Location: app/Transformers/v1/Account/SRInternationalChargeTransformer.php
B2B Flag:

Line 188: `'is_b2b' => $AWB->order['shipping_method'] == Order::SHIPPING_METHOD_B2B ? true : false`
9. Order Transformers
Location: app/Transformers/v1/Orders/OrdersTransformer.php
B2B Flag:

Line 479: "is_b2b" => $order->shipping_method == Order::SHIPPING_METHOD_B2B ? true : false
10. Bulk Actions
Location: app/Http/Controllers/v1/Courier/AssignAwbController.php
B2B-Specific:

Line 7862: Bulk return actions filter by shipping_method = 'B2B'
Summary: What Runs ONLY for B2B (Not B2C)
Serviceability: B2bServiceability class with B2B-specific zone/rate stashes
Weight Calculations: get_b2b_volumetric_divisor() and get_b2b_volumetric_multiplier()
Box Details: Order::updateBoxDetails() for box information
International B2B: CargoX quote jobs, heavy/bulky reports, special tags
Order Filtering: All queries filter by shipping_method = 'B2B'
AWB Assignment: Uses B2B-specific serviceability and recommendation methods
Display Logic: Shows "Business" vs "Customer", hides dimensions, shows box info
Product Handling: Different HSN/SKU mapping for box products
Recommendation for Merging Routes
Since both routes call the same storeAdHoc() method and B2B is determined by shipping_method parameter (not route path), you can:

Keep a single route: create/adhoc
Remove b2b/create/adhoc route
Ensure all callers pass shipping_method: 'B2B' for B2B orders
All existing B2B logic will continue to work based on shipping_method check
