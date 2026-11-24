
### Prerequisites
- Import OmniSegment SDK in your project.
- Ensure that the OmniSegment is properly initialized and configured.

## App Open
### Syntax and Usage

```java
OmniSegment.trackEvent(OSGEvent.appOpen());
```


## Complete Registration
### Syntax and Usage

- Tracking with Email:
```java
import com.bebittech.omnisegment.OmniSegment;
import com.bebittech.omnisegment.OSGEvent;

registerButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        String location = "app://registerActivity";
        String locationTitle = "註冊";
        Map<String, Object> label = new HashMap<>();
        label.put("email", email);

        OSGEvent event = OSGEvent.completeRegistration(label);
        event.locationTitle = locationTitle;
        event.location = location;

        OmniSegment.trackEvent(event);
    }
});
```
- Tracking with Registration Type:
```java
import com.bebittech.omnisegment.OmniSegment;
import com.bebittech.omnisegment.OSGEvent;

registerButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        String location = "app://registerActivity";
        String locationTitle = "註冊";
        Map<String, Object> label = new HashMap<>();
        label.put("regType", regType);

        OSGEvent event = OSGEvent.completeRegistration(label);
        event.locationTitle = locationTitle;
        event.location = location;

        OmniSegment.trackEvent(event);
    }
});
```
- Tracking when Email is optional:
```java
import com.bebittech.omnisegment.OmniSegment;
import com.bebittech.omnisegment.OSGEvent;

registerButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        String location = "app://registerActivity";
        String locationTitle = "註冊";
        Map<String, Object> label = new HashMap<>();
        if (email != null && !email.isEmpty()) {
            label.put("email", email);
        }

        OSGEvent event = OSGEvent.completeRegistration(label);
        event.locationTitle = locationTitle;
        event.location = location;

        OmniSegment.trackEvent(event);
    }
});
```
### Explanation
- Every key in `label` is optional. Include a key only when you have a value for it.
- OmniSegment writes these keys to the customer profile: `email`, `regType`, `gender`, `birthdayYear`, `city`, `first_name`, `last_name`. `phone` is not accepted; import it with member data.
- If you have no values, pass an empty `Map`. Do not pass `null`: `OmniSegment.trackEvent` throws `NullPointerException`.
- Send this event once, when the registration completes.
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="895" alt="截圖 2024-01-23 下午12 08 11" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/24e24809-e951-42c6-ba85-1099dd206fdb">

## Product Impressions
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

private void initRecyclerView() {
   List<OSGProduct> osgProducts = new ArrayList<>();
        for (PopularDomain item : items) {
            OSGProduct osgProduct = new OSGProduct(item.getId(), item.getTitle());
            osgProduct.price = (int) item.getPrice();

            osgProducts.add(osgProduct);
        }

        OSGEvent event = OSGEvent.productImpression(osgProducts);
        event.locationTitle = "ポケットモンスター";
        event.location = "app://productList";
        OmniSegment.trackEvent(event);
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="893" alt="截圖 2024-01-23 下午12 08 23" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/374e7ba0-6164-40d0-9d3c-e03e61cb446f">

#### For pages without products, create a product impression event using an empty OSGProduct list to track page views, ensuring complete user engagement analytics.

### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

private void initRecyclerView() {
   // Create an empty list of OSGProduct objects
   List<OSGProduct> osgProducts = new ArrayList<>();

   // Create a product impression event with the empty product list
   OSGEvent event = OSGEvent.productImpression(osgProducts);
   event.locationTitle = "ポケットモンスター";
   event.location = "app://productList";
   OmniSegment.trackEvent(event);
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.
<img width="893" alt="298802637-374e7ba0-6164-40d0-9d3c-e03e61cb446f (1)" src="https://github.com/user-attachments/assets/0b70a442-7b5c-452d-a2b4-5198e06ff16b" />

## Product Clicks
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

private void initRecyclerView() {
  adapterPupolar.setOnItemClickListener(item -> {

            OSGProduct clickedProduct = new OSGProduct(item.getTitle(), item.getTitle());
            clickedProduct.price = (int) item.getPrice();

            OSGEvent clickEvent = OSGEvent.productClicked(Collections.singletonList(clickedProduct));
            clickEvent.locationTitle = "ポケットモンスター";
            clickEvent.location = "app://productList";
            OmniSegment.trackEvent(clickEvent);
        });

}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="893" alt="截圖 2024-01-23 下午12 24 00" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/7ced822f-5505-4c24-9a94-91275c396ba4">

## Product detail Impressions
### Syntax and Usage
```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OSGRecommendProduct;
import com.bebittech.omnisegment.OSGRecommendRequest;
import com.bebittech.omnisegment.OmniSegment;

public class DetailActivity extends AppCompatActivity implements OSGRecommendRequest.Callback {

@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_detail);

        managmentCart = new ManagmentCart(this);

        initView();
        getBundle();
    }

@Override
    protected void onResume() {
        super.onResume();
        OmniSegment.setCurrentPage("Detail");

        if (object != null) {

            OSGProduct product = new OSGProduct(object.getId(), object.getTitle());
            product.price = (int) object.getPrice();

            OSGEvent event = OSGEvent.productImpression(Arrays.asList(product));
            event.location = "app://productDetail";
            event.locationTitle = "ポケモンガラルずかん";
            OmniSegment.trackEvent(event);
        }

    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="893" alt="截圖 2024-01-23 下午12 35 28" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/a458cc49-baf0-408b-9d38-0fb297f07a9d">

## Add To Cart
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OSGRecommendProduct;
import com.bebittech.omnisegment.OSGRecommendRequest;
import com.bebittech.omnisegment.OmniSegment;

public class DetailActivity extends AppCompatActivity implements OSGRecommendRequest.Callback {

    private void getBundle() {
        object = (PopularDomain) getIntent().getSerializableExtra("object");
        int drawableResourceId = this.getResources().getIdentifier(object.getPicUrl(), "drawable", this.getPackageName());

        Glide.with(this)
                .load(drawableResourceId)
                .into(picItem);

        titleTxt.setText(object.getTitle());
        feeTxt.setText("$" + object.getPrice());
        descriptionTxt.setText(object.getDescription());
        reviewTxt.setText(object.getReview() + "");
        scoreTxt.setText(object.getScore() + "");

        addToCartBtn.setOnClickListener(v -> {
            object.setNumberInCart(numberOrder);
            managmentCart.insertFood(object);
            OSGProduct cartProduct = new OSGProduct(object.getId(), object.getTitle());
            cartProduct.price = (int) object.getPrice();

            OSGEvent cartEvent = OSGEvent.addToCart(Arrays.asList(cartProduct));
            cartEvent.location = "app://productDetail";
            cartEvent.locationTitle = "モクロー";
            OmniSegment.trackEvent(cartEvent);

        });
        backBtn.setOnClickListener(v -> finish());
    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="891" alt="截圖 2024-01-23 下午12 46 02" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/e199e006-7f84-4577-be4a-1f508e69aa97">

## Remove from Cart
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class ManagmentCart {
      public void minusNumberItem(ArrayList<PopularDomain> listItem,int position,ChangeNumberItemsListener changeNumberItemsListener){
        PopularDomain item = listItem.get(position);

        OSGProduct cartProduct = new OSGProduct(item.getId(), item.getTitle());
        cartProduct.price = (int) item.getPrice();

        if(listItem.get(position).getNumberInCart()==1){
            listItem.remove(position);
        }else{
            listItem.get(position).setNumberInCart(listItem.get(position).getNumberInCart()-1);
        }

        OSGEvent cartEvent = OSGEvent.removeFromCart(Arrays.asList(cartProduct));
        cartEvent.location = "app://cart";
        cartEvent.locationTitle = "Cart Page";
        OmniSegment.trackEvent(cartEvent);

        tinyDB.putListObject("CartList",listItem);
        changeNumberItemsListener.change();
    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="895" alt="截圖 2024-01-23 下午1 24 58" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/f22772b3-be1f-43a9-bac8-eef76a503da4">

## Checkout
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class CartActivity extends AppCompatActivity {
  @Override
    protected void onResume() {
        super.onResume();
        OmniSegment.setCurrentPage("cart");

        List<OSGProduct> productsInCart = getProductsInCart();
        OSGEvent checkoutEvent = OSGEvent.checkout(productsInCart);
        checkoutEvent.location = "app://cart";
        checkoutEvent.locationTitle = "Cart Page";
        OmniSegment.trackEvent(checkoutEvent);
    }

  private List<OSGProduct> getProductsInCart() {
        List<OSGProduct> products = new ArrayList<>();
        for (PopularDomain item : managmentCart.getListCart()) {
            OSGProduct product = new OSGProduct(item.getId(), item.getTitle());
            product.price = (int) item.getPrice();
            products.add(product);
        }
        return products;
    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="892" alt="截圖 2024-01-23 下午1 30 48" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/05cc45e5-1688-4488-83e3-6379846a4e31">

## Purchases
### Syntax and Usage
```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class CartActivity extends AppCompatActivity {
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cart);

        managmentCart = new ManagmentCart(this);

        initView();
        setVariable();
        calculateCart();
        initList();

        MaterialButton purchaseButton = findViewById(R.id.purchaseButton);
        
        purchaseButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                handlePurchase();
            }
        });
    }

  private void handlePurchase() {
        List<OSGProduct> productsInCart = getProductsInCart();

        String transactionId = UUID.randomUUID().toString();
        double percentTax = 0.02;
        double delivery = 10;
        tax = Math.round(managmentCart.getTotalFee() * percentTax * 100.0) / 100.0;

        double total = Math.round((managmentCart.getTotalFee() + tax + delivery) * 100) / 100;
        Double revenue = total;

        OSGEvent purchaseEvent = OSGEvent.purchase(transactionId, revenue.intValue(), productsInCart);
        purchaseEvent.location = "app://cart";
        purchaseEvent.locationTitle = "Cart Page";
        purchaseEvent.transactionShipping = String.valueOf(delivery);
        purchaseEvent.transactionTax = String.valueOf(tax);

        OmniSegment.trackEvent(purchaseEvent);
    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="883" alt="截圖 2024-01-23 下午2 38 19" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/e10e5b9b-ff19-43c8-a63c-bb28abb68570">

## Refund
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class CartActivity extends AppCompatActivity {
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cart);

        managmentCart = new ManagmentCart(this);

        initView();
        setVariable();
        calculateCart();
        initList();

        MaterialButton refundButton = findViewById(R.id.refundButton);
        
        refundButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                handleRefund();
            }
        });
    }

  private void handleRefund() {
        List<OSGProduct> productsInCart = getProductsInCart();

        String transactionId = UUID.randomUUID().toString();
        double percentTax = 0.02;
        double delivery = 10;
        tax = Math.round(managmentCart.getTotalFee() * percentTax * 100.0) / 100.0;

        double total = Math.round((managmentCart.getTotalFee() + tax + delivery) * 100) / 100;
        Double revenue = total;

        OSGEvent refundEvent = OSGEvent.refund(transactionId, revenue.intValue(), productsInCart);
        refundEvent.location = "app://cart";
        refundEvent.locationTitle = "Cart Page";
        refundEvent.transactionShipping = String.valueOf(delivery);
        refundEvent.transactionTax = String.valueOf(tax);

        OmniSegment.trackEvent(refundEvent);
    }
}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="889" alt="截圖 2024-01-23 下午2 39 37" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/38d3547e-f56d-4de9-9ac1-67f030e3f404">

## Submit a search
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class MainActivity extends AppCompatActivity {
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        initRecyclerView();
        bottomNavigation();
        setupSearchListener();
    }
  private void setupSearchListener() {
        EditText searchEditText = findViewById(R.id.editTextText);
        searchEditText.setOnEditorActionListener((v, actionId, event) -> {
            if (actionId == EditorInfo.IME_ACTION_SEARCH || actionId == 0) {
                submitSearchEvent(v.getText().toString());
                return true;
            }
            return false;
        });
    }
  private void submitSearchEvent(String searchQuery) {
        Map<String, Object> searchLabel = new HashMap<>();
        searchLabel.put("search_string", searchQuery);

        OSGEvent searchEvent = OSGEvent.search(searchLabel);
        searchEvent.location = "app://HomePage";
        searchEvent.locationTitle = "Home page";
        OmniSegment.trackEvent(searchEvent);
        
    }

}
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="891" alt="截圖 2024-01-23 下午2 57 37" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/9c006b44-7979-491e-8af3-19af7156e093">

## Custom Event

Please ensure the custom event predefined in OmniSegment as per the guidelines on [Custom Event documentation](https://github.com/omnitag/omnitag/wiki/%E8%87%AA%E5%AE%9A%E7%BE%A9%E4%BA%8B%E4%BB%B6-Custom-Event)


### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class DetailActivity extends AppCompatActivity implements OSGRecommendRequest.Callback {
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_detail);

        ImageView starIcon = findViewById(R.id.star);
        starIcon.setOnClickListener(v -> {
            toggleStarEffect();
            submitCustomEvent();
        });

        managmentCart = new ManagmentCart(this);

        initView();
        getBundle();
    }

    private void toggleStarEffect() {
        ImageView starIcon = findViewById(R.id.star);
        starIcon.setImageResource(R.drawable.star_filled);
    }

    private void submitCustomEvent() {
        OSGEvent customEvent = OSGEvent.custom("SubscriptionEmail", "RENEE@bebit-tech.com");
        customEvent.location = "app://detailPage";
        customEvent.locationTitle = "Detail Page";
        OmniSegment.trackEvent(customEvent);
    }

}
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="888" alt="截圖 2024-01-23 下午3 13 16" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/80c4f7b3-d65e-4115-b772-df9124301a39">

## Add To Wishlist
### Syntax and Usage

```java
import com.bebittech.omnisegment.OSGEvent;
import com.bebittech.omnisegment.OSGProduct;
import com.bebittech.omnisegment.OmniSegment;

public class DetailActivity extends AppCompatActivity implements OSGRecommendRequest.Callback {
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_detail);

        ImageView starIcon = findViewById(R.id.star);
        starIcon.setOnClickListener(v -> {
            toggleStarEffect();
            submitWishEvent(object.getId(), object.getTitle(), (int) object.getPrice());
        });

        managmentCart = new ManagmentCart(this);

        initView();
        getBundle();
    }

    private void toggleStarEffect() {
        ImageView starIcon = findViewById(R.id.star);
        starIcon.setImageResource(R.drawable.star_filled);
    }

    private void submitWishEvent(String productId, String productName, int productPrice) {
        OSGProduct product = new OSGProduct(productId, productName);
        product.price = productPrice;

        OSGEvent wishEvent = OSGEvent.addToWishlist(Arrays.asList(product));
        wishEvent.location = "app://detailPage";
        wishEvent.locationTitle = "Detail Page";

        OmniSegment.trackEvent(wishEvent);
    }

}
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="891" alt="截圖 2024-01-23 下午3 22 21" src="https://github.com/beBit-tech/app-popup-android-sdk/assets/32828379/39589344-2ea5-4b18-8aa8-4d17903386c8">
