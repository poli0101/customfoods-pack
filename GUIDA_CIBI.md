# HarvestFest — Guida Completa ai 98 Cibi

Elenco completo dei **98 cibi personalizzati** registrati nel plugin **CustomFoods** (`FoodRegistry.java`, `FoodDefinition.java`, `FoodManager.java`).

### Come funzionano statistiche ed effetti
- **Comando**: `/food` elenca tutti gli ID; `/food <id> [quantità]` assegna da `1` a `64` unità del cibo scelto.
- **Fame (cosciotti)**: in `FoodManager.applyEffects`, `nutrition` rappresenta i mezzi cosciotti ripristinati (`2 punti = 1 cosciotto`, massimo `20` = 10 cosciotti).
- **Saturazione**: calcolata dal plugin come `Math.min(saturazioneAttuale + nutrition × mod., fameAttuale)`.
- **Effetti di pozione**: applicati al consumo (`20 tick = 1 s`; dove non indicata, la probabilità di attivazione è **100%**).
- **Crafting**: nel plugin non è presente `RecipeManager.java` (nessuna ricetta di crafting definita); tutti i cibi si ottengono tramite il comando `/food`.

| Icona | Nome | Comando | Statistiche | Effetti / Crafting |
|:---:|---|---|---|---|
| ![Golden Raisin](icons/golden_raisin.png) | **Golden Raisin** | `/food golden_raisin` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Honeyed Apple](icons/honeyed_apple.png) | **Honeyed Apple** | `/food honeyed_apple` | **6** fame (3 cosciotti) · **+4,8** sat. *(mod. 0,8)* | Velocità (`SPEED`) **I** — 30 s (600 tick) · *Solo `/food`* |
| ![Crystal Berry](icons/crystal_berry.png) | **Crystal Berry** | `/food crystal_berry` | **4** fame (2 cosciotti) · **+2,4** sat. *(mod. 0,6)* | Rigenerazione (`REGENERATION`) **I** — 5 s (100 tick) (50%) · *Solo `/food`* |
| ![Spiced Loaf](icons/spiced_loaf.png) | **Spiced Loaf** | `/food spiced_loaf` | **7** fame (3,5 cosciotti) · **+4,9** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Banana Bread](icons/banana_bread.png) | **Banana Bread** | `/food banana_bread` | **7** fame (3,5 cosciotti) · **+6,3** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Cinnamon Roll](icons/cinnamon_roll.png) | **Cinnamon Roll** | `/food cinnamon_roll` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Velocità (`SPEED`) **I** — 15 s (300 tick) · *Solo `/food`* |
| ![Maple Cookie](icons/maple_cookie.png) | **Maple Cookie** | `/food maple_cookie` | **3** fame (1,5 cosciotti) · **+1,5** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Ginger Snap](icons/ginger_snap.png) | **Ginger Snap** | `/food ginger_snap` | **2** fame (1 cosciotto) · **+0,8** sat. *(mod. 0,4)* | Salto potenziato (`JUMP_BOOST`) **I** — 15 s (300 tick) · *Solo `/food`* |
| ![Stuffed Mushroom](icons/stuffed_mushroom.png) | **Stuffed Mushroom** | `/food stuffed_mushroom` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Cream Soup](icons/cream_soup.png) | **Cream Soup** | `/food cream_soup` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Tomato Bisque](icons/tomato_bisque.png) | **Tomato Bisque** | `/food tomato_bisque` | **6** fame (3 cosciotti) · **+5,4** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Pumpkin Stew](icons/pumpkin_stew.png) | **Pumpkin Stew** | `/food pumpkin_stew` | **8** fame (4 cosciotti) · **+4,8** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Corn Cob](icons/corn_cob.png) | **Corn Cob** | `/food corn_cob` | **3** fame (1,5 cosciotti) · **+0,9** sat. *(mod. 0,3)* | Nessun effetto · *Solo `/food`* |
| ![Buttered Corn](icons/buttered_corn.png) | **Buttered Corn** | `/food buttered_corn` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Popcorn](icons/popcorn.png) | **Popcorn** | `/food popcorn` | **2** fame (1 cosciotto) · **+0,4** sat. *(mod. 0,2)* | Nessun effetto · *Solo `/food`* |
| ![Candied Popcorn](icons/candied_popcorn.png) | **Candied Popcorn** | `/food candied_popcorn` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Velocità (`SPEED`) **I** — 10 s (200 tick) · *Solo `/food`* |
| ![Roasted Potato](icons/roasted_potato.png) | **Roasted Potato** | `/food roasted_potato` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Loaded Potato](icons/loaded_potato.png) | **Loaded Potato** | `/food loaded_potato` | **8** fame (4 cosciotti) · **+8** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Potato Chips](icons/potato_chips.png) | **Potato Chips** | `/food potato_chips` | **2** fame (1 cosciotto) · **+0,4** sat. *(mod. 0,2)* | Nessun effetto · *Solo `/food`* |
| ![Sweet Potato Fries](icons/sweet_potato_fries.png) | **Sweet Potato Fries** | `/food sweet_potato_fries` | **5** fame (2,5 cosciotti) · **+2,5** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Onion Ring](icons/onion_ring.png) | **Onion Ring** | `/food onion_ring` | **4** fame (2 cosciotti) · **+1,6** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Garlic Bread](icons/garlic_bread.png) | **Garlic Bread** | `/food garlic_bread` | **6** fame (3 cosciotti) · **+3,6** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Cheese Wedge](icons/cheese_wedge.png) | **Cheese Wedge** | `/food cheese_wedge` | **5** fame (2,5 cosciotti) · **+3,5** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Cheese Wheel Slice](icons/cheese_wheel_slice.png) | **Cheese Wheel Slice** | `/food cheese_wheel_slice` | **8** fame (4 cosciotti) · **+8** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Grilled Cheese](icons/grilled_cheese.png) | **Grilled Cheese** | `/food grilled_cheese` | **8** fame (4 cosciotti) · **+7,2** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Mac And Cheese](icons/mac_and_cheese.png) | **Mac And Cheese** | `/food mac_and_cheese` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Cheesecake Slice](icons/cheesecake_slice.png) | **Cheesecake Slice** | `/food cheesecake_slice` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Strawberry Cake Slice](icons/strawberry_cake_slice.png) | **Strawberry Cake Slice** | `/food strawberry_cake_slice` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Chocolate Cake Slice](icons/chocolate_cake_slice.png) | **Chocolate Cake Slice** | `/food chocolate_cake_slice` | **8** fame (4 cosciotti) · **+6,4** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Red Velvet Cake Slice](icons/red_velvet_cake_slice.png) | **Red Velvet Cake Slice** | `/food red_velvet_cake_slice` | **7** fame (3,5 cosciotti) · **+6,3** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Carrot Cake Slice](icons/carrot_cake_slice.png) | **Carrot Cake Slice** | `/food carrot_cake_slice` | **6** fame (3 cosciotti) · **+4,8** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Birthday Cake Slice](icons/birthday_cake_slice.png) | **Birthday Cake Slice** | `/food birthday_cake_slice` | **9** fame (4,5 cosciotti) · **+9** sat. *(mod. 1)* | Rigenerazione (`REGENERATION`) **II** — 10 s (200 tick) · *Solo `/food`* |
| ![Brownie](icons/brownie.png) | **Brownie** | `/food brownie` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Rigenerazione (`REGENERATION`) **I** — 4 s (80 tick) (30%) · *Solo `/food`* |
| ![Blondie](icons/blondie.png) | **Blondie** | `/food blondie` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Chocolate Chip Cookie](icons/chocolate_chip_cookie.png) | **Chocolate Chip Cookie** | `/food chocolate_chip_cookie` | **4** fame (2 cosciotti) · **+2** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Double Choc Cookie](icons/double_choc_cookie.png) | **Double Choc Cookie** | `/food double_choc_cookie` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Oatmeal Cookie](icons/oatmeal_cookie.png) | **Oatmeal Cookie** | `/food oatmeal_cookie` | **3** fame (1,5 cosciotti) · **+1,5** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Snickerdoodle](icons/snickerdoodle.png) | **Snickerdoodle** | `/food snickerdoodle` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Fudge Cube](icons/fudge_cube.png) | **Fudge Cube** | `/food fudge_cube` | **4** fame (2 cosciotti) · **+2** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Caramel Chew](icons/caramel_chew.png) | **Caramel Chew** | `/food caramel_chew` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Toffee Bar](icons/toffee_bar.png) | **Toffee Bar** | `/food toffee_bar` | **3** fame (1,5 cosciotti) · **+1,5** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Peanut Brittle](icons/peanut_brittle.png) | **Peanut Brittle** | `/food peanut_brittle` | **4** fame (2 cosciotti) · **+1,6** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Nougat Bar](icons/nougat_bar.png) | **Nougat Bar** | `/food nougat_bar` | **4** fame (2 cosciotti) · **+2** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Chocolate Bar](icons/chocolate_bar.png) | **Chocolate Bar** | `/food chocolate_bar` | **4** fame (2 cosciotti) · **+2** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Dark Chocolate Bar](icons/dark_chocolate_bar.png) | **Dark Chocolate Bar** | `/food dark_chocolate_bar` | **3** fame (1,5 cosciotti) · **+1,2** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![White Chocolate Bar](icons/white_chocolate_bar.png) | **White Chocolate Bar** | `/food white_chocolate_bar` | **4** fame (2 cosciotti) · **+1,6** sat. *(mod. 0,4)* | Nessun effetto · *Solo `/food`* |
| ![Mint Chocolate Bar](icons/mint_chocolate_bar.png) | **Mint Chocolate Bar** | `/food mint_chocolate_bar` | **4** fame (2 cosciotti) · **+2** sat. *(mod. 0,5)* | Nessun effetto · *Solo `/food`* |
| ![Lollipop](icons/lollipop.png) | **Lollipop** | `/food lollipop` | **2** fame (1 cosciotto) · **+0,4** sat. *(mod. 0,2)* | Velocità (`SPEED`) **I** — 15 s (300 tick) · *Solo `/food`* |
| ![Rock Candy](icons/rock_candy.png) | **Rock Candy** | `/food rock_candy` | **2** fame (1 cosciotto) · **+0,6** sat. *(mod. 0,3)* | Nessun effetto · *Solo `/food`* |
| ![Cotton Candy](icons/cotton_candy.png) | **Cotton Candy** | `/food cotton_candy` | **3** fame (1,5 cosciotti) · **+0,9** sat. *(mod. 0,3)* | Salto potenziato (`JUMP_BOOST`) **I** — 15 s (300 tick) · *Solo `/food`* |
| ![Gummy Bear](icons/gummy_bear.png) | **Gummy Bear** | `/food gummy_bear` | **2** fame (1 cosciotto) · **+0,6** sat. *(mod. 0,3)* | Salto potenziato (`JUMP_BOOST`) **I** — 10 s (200 tick) · *Solo `/food`* |
| ![Gummy Worm](icons/gummy_worm.png) | **Gummy Worm** | `/food gummy_worm` | **2** fame (1 cosciotto) · **+0,4** sat. *(mod. 0,2)* | Nessun effetto · *Solo `/food`* |
| ![Jelly Bean](icons/jelly_bean.png) | **Jelly Bean** | `/food jelly_bean` | **1** fame (0,5 cosciotti) · **+0,2** sat. *(mod. 0,2)* | Nessun effetto · *Solo `/food`* |
| ![Cherry Pie Slice](icons/cherry_pie_slice.png) | **Cherry Pie Slice** | `/food cherry_pie_slice` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Apple Pie Slice](icons/apple_pie_slice.png) | **Apple Pie Slice** | `/food apple_pie_slice` | **7** fame (3,5 cosciotti) · **+4,9** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Berry Pie Slice](icons/berry_pie_slice.png) | **Berry Pie Slice** | `/food berry_pie_slice` | **6** fame (3 cosciotti) · **+4,8** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Pecan Pie Slice](icons/pecan_pie_slice.png) | **Pecan Pie Slice** | `/food pecan_pie_slice` | **8** fame (4 cosciotti) · **+7,2** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Meat Pie Slice](icons/meat_pie_slice.png) | **Meat Pie Slice** | `/food meat_pie_slice` | **9** fame (4,5 cosciotti) · **+9** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Shepherds Pie](icons/shepherds_pie.png) | **Shepherds Pie** | `/food shepherds_pie` | **10** fame (5 cosciotti) · **+10** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Chicken Pot Pie Slice](icons/chicken_pot_pie_slice.png) | **Chicken Pot Pie Slice** | `/food chicken_pot_pie_slice` | **8** fame (4 cosciotti) · **+7,2** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Beef Wellington Slice](icons/beef_wellington_slice.png) | **Beef Wellington Slice** | `/food beef_wellington_slice` | **10** fame (5 cosciotti) · **+10** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Ham Sandwich](icons/ham_sandwich.png) | **Ham Sandwich** | `/food ham_sandwich` | **8** fame (4 cosciotti) · **+7,2** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Turkey Sandwich](icons/turkey_sandwich.png) | **Turkey Sandwich** | `/food turkey_sandwich` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Club Sandwich](icons/club_sandwich.png) | **Club Sandwich** | `/food club_sandwich` | **10** fame (5 cosciotti) · **+10** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Egg Salad Sandwich](icons/egg_salad_sandwich.png) | **Egg Salad Sandwich** | `/food egg_salad_sandwich` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Blt Sandwich](icons/blt_sandwich.png) | **Blt Sandwich** | `/food blt_sandwich` | **8** fame (4 cosciotti) · **+6,4** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Philly Cheesesteak](icons/philly_cheesesteak.png) | **Philly Cheesesteak** | `/food philly_cheesesteak` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Hamburger](icons/hamburger.png) | **Hamburger** | `/food hamburger` | **9** fame (4,5 cosciotti) · **+9** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Cheeseburger](icons/cheeseburger.png) | **Cheeseburger** | `/food cheeseburger` | **10** fame (5 cosciotti) · **+10** sat. *(mod. 1)* | Nessun effetto · *Solo `/food`* |
| ![Double Cheeseburger](icons/double_cheeseburger.png) | **Double Cheeseburger** | `/food double_cheeseburger` | **12** fame (6 cosciotti) · **+14,4** sat. *(mod. 1,2)* | Nessun effetto · *Solo `/food`* |
| ![Hotdog](icons/hotdog.png) | **Hotdog** | `/food hotdog` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Chili Hotdog](icons/chili_hotdog.png) | **Chili Hotdog** | `/food chili_hotdog` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Corndog](icons/corndog.png) | **Corndog** | `/food corndog` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Chicken Wrap](icons/chicken_wrap.png) | **Chicken Wrap** | `/food chicken_wrap` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Fish Taco](icons/fish_taco.png) | **Fish Taco** | `/food fish_taco` | **6** fame (3 cosciotti) · **+4,8** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Beef Taco](icons/beef_taco.png) | **Beef Taco** | `/food beef_taco` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Burrito](icons/burrito.png) | **Burrito** | `/food burrito` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Quesadilla](icons/quesadilla.png) | **Quesadilla** | `/food quesadilla` | **7** fame (3,5 cosciotti) · **+4,9** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Nachos](icons/nachos.png) | **Nachos** | `/food nachos` | **6** fame (3 cosciotti) · **+3,6** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Chili Bowl](icons/chili_bowl.png) | **Chili Bowl** | `/food chili_bowl` | **8** fame (4 cosciotti) · **+7,2** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Ramen Bowl](icons/ramen_bowl.png) | **Ramen Bowl** | `/food ramen_bowl` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Pho Bowl](icons/pho_bowl.png) | **Pho Bowl** | `/food pho_bowl` | **8** fame (4 cosciotti) · **+6,4** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Miso Soup](icons/miso_soup.png) | **Miso Soup** | `/food miso_soup` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Fried Rice](icons/fried_rice.png) | **Fried Rice** | `/food fried_rice` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Sushi Roll](icons/sushi_roll.png) | **Sushi Roll** | `/food sushi_roll` | **6** fame (3 cosciotti) · **+4,8** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Salmon Sushi Roll](icons/salmon_sushi_roll.png) | **Salmon Sushi Roll** | `/food salmon_sushi_roll` | **7** fame (3,5 cosciotti) · **+5,6** sat. *(mod. 0,8)* | Nessun effetto · *Solo `/food`* |
| ![Fried Noodles](icons/fried_noodles.png) | **Fried Noodles** | `/food fried_noodles` | **7** fame (3,5 cosciotti) · **+4,9** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Dumplings](icons/dumplings.png) | **Dumplings** | `/food dumplings` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Spring Rolls](icons/spring_rolls.png) | **Spring Rolls** | `/food spring_rolls` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Nessun effetto · *Solo `/food`* |
| ![Teriyaki Chicken](icons/teriyaki_chicken.png) | **Teriyaki Chicken** | `/food teriyaki_chicken` | **9** fame (4,5 cosciotti) · **+8,1** sat. *(mod. 0,9)* | Nessun effetto · *Solo `/food`* |
| ![Honey Glazed Ham](icons/honey_glazed_ham.png) | **Honey Glazed Ham** | `/food honey_glazed_ham` | **11** fame (5,5 cosciotti) · **+12,1** sat. *(mod. 1,1)* | Rigenerazione (`REGENERATION`) **I** — 7,5 s (150 tick) · *Solo `/food`* |
| ![Roast Dinner](icons/roast_dinner.png) | **Roast Dinner** | `/food roast_dinner` | **11** fame (5,5 cosciotti) · **+12,1** sat. *(mod. 1,1)* | Nessun effetto · *Solo `/food`* |
| ![Steak And Eggs](icons/steak_and_eggs.png) | **Steak And Eggs** | `/food steak_and_eggs` | **10** fame (5 cosciotti) · **+11** sat. *(mod. 1,1)* | Nessun effetto · *Solo `/food`* |
| ![Breakfast Platter](icons/breakfast_platter.png) | **Breakfast Platter** | `/food breakfast_platter` | **12** fame (6 cosciotti) · **+14,4** sat. *(mod. 1,2)* | Rigenerazione (`REGENERATION`) **I** — 10 s (200 tick) · *Solo `/food`* |
| ![Fruit Salad Bowl](icons/fruit_salad_bowl.png) | **Fruit Salad Bowl** | `/food fruit_salad_bowl` | **6** fame (3 cosciotti) · **+4,2** sat. *(mod. 0,7)* | Nessun effetto · *Solo `/food`* |
| ![Smoothie](icons/smoothie.png) | **Smoothie** | `/food smoothie` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Velocità (`SPEED`) **II** — 20 s (400 tick) · *Solo `/food`* |
| ![Energy Smoothie](icons/energy_smoothie.png) | **Energy Smoothie** | `/food energy_smoothie` | **5** fame (2,5 cosciotti) · **+3** sat. *(mod. 0,6)* | Velocità (`SPEED`) **II** — 30 s (600 tick) · *Solo `/food`* |
| ![Healing Stew](icons/healing_stew.png) | **Healing Stew** | `/food healing_stew` | **6** fame (3 cosciotti) · **+3,6** sat. *(mod. 0,6)* | Rigenerazione (`REGENERATION`) **II** — 10 s (200 tick) · *Solo `/food`* |
