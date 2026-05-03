# Comprehensive Project Plan: WashMate (Laundry Delivery App)

**Objective:** Build a full-stack, three-sided marketplace mobile application (Customer, Cleaner, Driver) for laundry delivery. The app features two distinct service modes: **Home Care** (weight-based, fulfilled by freelance home cleaners) and **Procare** (item-based, fulfilled by professional laundries), with a dedicated driver fleet handling all logistics and a dual-rating quality control system.

---

## 1. Recommended Tech Stack
* **Frontend (Mobile):** React Native (Expo) or Flutter (ideal for cross-platform iOS/Android).
* **Backend:** Node.js with Express (or Firebase/Supabase for rapid development).
* **Database:** PostgreSQL (Relational structure is essential for complex multi-role order tracking).
* **Payment Gateway:** Stripe API (Customer payments routed entirely to the platform; no automated split-routing).
* **Storage:** AWS S3 or Firebase Storage (for storing Procare damage-protection photos).

---

## 2. Core Application Flows

### A. Client Onboarding Flow
1. **Phone Verification:** OTP (One-Time Password) via SMS to verify identity.
2. **Address Setup:** A map interface (Google Maps/Mapbox API) where the user drops a pin for precise GPS coordinates. Includes fields for Apartment/Suite number and "Delivery Instructions".
3. **Welcome Dashboard:** Direct routing to the main Home Care vs. Procare selection screen.

### B. Mode A: Home Care Flow (Gig-Economy / Housewives)
1. **Selection:** User selects "Home Care" and chooses 3 kg, 5 kg, or 10 kg base packages.
2. **Ironing Add-on:** A toggle to "Add Ironing" which applies a fixed flat fee that varies depending on the selected weight tier.
3. **Item Manifest:** User inputs an expected item count (e.g., "1 shirt, 3 pants") so the cleaner can verify.
4. **Driver Pickup & Weight Verification:** * The driver manually weighs the laundry bag and types the exact weight into the Driver App.
   * *Dynamic Pricing:* If actual weight > ordered tier, price recalculates: `(Actual Weight - Ordered Tier) * Custom Overweight Rate per Kg`.
5. **Fulfillment:** Driver delivers to a matched Home Cleaner.

### C. Mode B: Procare Flow (Professional Laundries)
1. **Selection:** User selects "Procare" and adds specific items to an itemized cart.
2. **Photo Verification:** For every item added, the UI mandates a photo upload using the native camera to protect against post-wash damage claims.
3. **Fulfillment:** Driver picks up and delivers to a commercial laundry facility.

### D. Logistics & Ratings Journey (For Both Modes)
1. **Leg 1 (Pickup):** Driver accepts, picks up from Customer, delivers to Cleaner.
2. **Processing:** Cleaner finishes the wash and taps "Ready for Return".
3. **Leg 2 (Return):** Driver accepts, picks up from Cleaner, delivers to Customer. Order status changes to `completed`.
4. **Dual Rating:** Customer is prompted to rate the Cleaner (wash quality) and the Driver(s) (logistics professionalism) on a 1-5 star scale.

---

## 3. Database Schema Architecture

* **Users Table**
  * `id`, `phone_number`, `role` (`customer`, `home_cleaner`, `pro_laundry`, `driver`, `admin`), `address_coordinates`, `delivery_instructions`.
  * `average_rating` (Decimal), `total_reviews` (Integer).

* **Orders Table**
  * `id`, `customer_id`, `provider_id`, `pickup_driver_id`, `return_driver_id`, `service_mode`, `status`, `base_price`, `final_total_price`.

* **Order_Details Table (Polymorphic)**
  * `order_id`
  * `ordered_weight_tier`, `ironing_added`, `ironing_fee`, `expected_items` (JSONB Array)
  * `actual_weight`, `weight_adjustment_fee`
  * `procare_items` (JSONB Array with `photo_urls`)

* **Driver_Logs Table (For Admin Payouts)**
  * `id`, `driver_id`, `order_id`, `trip_type` (`pickup`, `return`), `completed_at`.

* **Reviews Table (New)**
  * `id`, `order_id`, `reviewer_id` (Customer), `reviewee_id` (Provider), `target_role` (`cleaner`, `pickup_driver`, `return_driver`), `rating` (Integer), `feedback_text`.

---

## 4. Development Roadmap (Phases)

### Phase 1: Auth & Client Onboarding
* Setup repo, backend, DB. Implement Phone OTP. Build map-based address pin dropping.

### Phase 2: Main UI/UX & Complex Carts
* **Home Care UI:** Weight selection, dynamic Ironing pricing, Item Manifest counter.
* **Procare UI:** Itemized cart, Native Camera integration for mandatory photo uploads.

### Phase 3: Order Creation & Logistics Backend
* Implement checkout summary. Build cloud storage for Procare images. Write dynamic pricing math for weight adjustments.

### Phase 4: Provider Portals (Cleaners)
* Build "Home Cleaner" and "Pro Laundry" dashboards. Implement "Ready for Return" status triggers. 

### Phase 5: Driver Portal & Dispatch
* Build Driver map-dashboard. Implement broadcasting to nearby drivers.
* Build the manual weight entry UI for drivers. Write webhook to recalculate Stripe capture if `actual_weight` > `ordered_weight_tier`. Log trips to `Driver_Logs`.

### Phase 6: Ratings, Admin & Payouts
* Build the Customer Rating Modal triggering on `completed` status (handling logic for rating both cleaner and driver). 
* Integrate `average_rating` display on Provider apps.
* Build the Admin Report View to query `Driver_Logs` for manual off-platform payouts.
