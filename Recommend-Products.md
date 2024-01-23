

### 1. Make a request

Using `OSGRecommendRequest` to make a request:

##### java

```java
OSGRecommendRequest request = new OSGRecommendRequest(OSGRecommendRequest.Type.USER_ITEM_EMBEDDING, 10);
```

##### Properties

| Property            | Type         | Description                                                                                 |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------- |
| type                | Enum         | The type of recommendation. Has types: `USER_ITEM_EMBEDDING`, `ALSO_BOUGHT`, `ALSO_VIEWED`. |
| quantity            | Integer      | The number of recommendations to return. Max value is 30.                                   |
| productIds          | List<String> | The product ids to get recommendations for. Max count is 10.                                |
| productTags         | List<String> | The product tags to get recommendations for.                                                |
| productCategories   | List<String> | The product categories to get recommendations for.                                          |
| excludedProductIds  | List<String> | The product ids to exclude from recommendations. Max count is 10.                           |
| excludedProductTags | List<String> | The product tags to exclude from recommendations.                                           |

### 2. Send the request

To send the request and fetch recommended products, you can use the `fetchRecommendProduct` method in `OmniSegment` with:

##### Step 1. Implement `OSGRecommendRequest.Callback`

```java
public interface Callback {
    void onComplete(List<OSGRecommendProduct> products);
}
```

##### Step 2. Call `fetchRecommendProduct`

```java
OmniSegment.fetchRecommendProduct(request, this);
```

##### Properties

| Property         | Type                  | Description                    |
| ---------------- | --------------------- | ------------------------------ |
| id               | String                | The product id.                |
| name             | String                | The product name.              |
| price            | String                | The product price.             |
| url              | String                | The product url sting.         |
| imageUrl         | String                | The product image url.         |
| additionalImages | List<AdditionalImage> | The product additional photos. |
| specialPrice     | String                | The product special price.     |

##### AdditionalImage

| Property | Type   | Description     |
| -------- | ------ | --------------- |
| name     | String | The image name. |
| url      | String | The image url.  |