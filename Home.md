# Gift Recommendation System – Backend API & Data Science Overview


## 🎯 Functional requirements

My wishlist - get the gift for me!

In the Minimum Viable Product scope:

Wish List creator:
1. As a Wish List Creator, I can sign up or log in and log out from WishUb with my selected user name and password.
2. As a Wish List creator, I can create, view, manage and delete one or many wishlists.  
- A new wishlist is created as an empty list.
- I can create/update a list title and description (visible to others), select an occasion and an expiration date (or never expires).
- I can mark the list as active or expired. When expired, others can still view the list, with a clear "Expired" label.
3. As a Wish List creator, I can add/view/update/delete wishes (items I want people to buy) in the selected Wishlist.
- Each Wish will include a title, details (optional), a link to a specific item in the store (optional), and quantity.
4. As a Wish List Creator, I can add Wishes manually or use a recommendation system to populate my Wishlist.
5. As a Wish List Creator, I can add an item to the wishlist from a list of recommended items.
6. As a Wish List Creator, I can generate and share a public link to the wishlist with anyone.

Anonymous Wish List visitor:
1. As an anonymous visitor, who has a public Wishlist URL, I can view the wishlist, including all the available and purchased items. 
2. As an anonymous visitor I can access the external link to the item in a store (when applicable).

Out of Scope:
1. Actual item purchase or checkout functionality.
2. As an event organizer - I can toggle a list setting: whether I the names of the gift purchasers and purchased items are visible to me.
3. For the MVP, only one person can create a list and many can see the list with the link, without logging in. TBD: To update the item status in the list (bought / available), people must share their name and email (only visible to the creator).
	

---
## 🎯 Purpose

This backend supports a gift recommendation system. It uses a machine learning model trained on synthetic data to suggest gift ideas based on user group context and demographics. Backend APIs manage user registration, group creation, and provide gift suggestions via model inference or popularity-based logic.

---
## 📊 Data Science Module

### Training Dataset Fields:
- `user_id` – numeric ID
- `user_name` – full name (for display only)
- `group` – the event type (e.g., "Birthday", "Wedding", "Graduation")
- `gift` – gift chosen (e.g., "Indoor Plant", "Smart Watch")
- `link` – product link
- `gender` – user gender
- `industry` – user's work field
- `age` – user age

### Features and Target:
- **Features**: group, gender, industry, age
- **Target**: gift

### Model:
- `LogisticRegression`
- `OneHotEncoder` for categorical features
- Trained in `model_trainer.py`
- Output: 
  - `wishlist_model.pkl` – trained model
  - `encoder.pkl` – fitted encoder

### Goal:
- Given a group and optional demographics, suggest top 3 predicted gifts.
- Alternatively, fallback to popular gifts for the selected group.

---

## 🧑‍💻 User Roles

| Role      | Description                                |
|-----------|--------------------------------------------|
| Admin     | Can view system-wide analytics             |
| Organizer | Creates a gift group and invites users     |
| User      | Joins groups and selects or receives gifts |

---
🧾 Clarification: Why Only These 3 Files Matter for Backend

The backend only needs three files to generate gift predictions:

gift_predictor.py – the script that makes predictions

wishlist_model.pkl – the trained model file

encoder.pkl – the encoder used during training for feature transformation

These three are all you need to generate top 3 gift suggestions.


gift_predictor.py – the script that makes predictions

wishlist_model.pkl – the trained model file

encoder.pkl – the encoder used during training for feature transformation

These three are all you need to generate top 3 gift suggestions.

The file wishlist_model.pkl is already a trained model – there's no need to re-train it. The logic inside gift_predictor.py loads this model and uses it to predict results based on the input data.

All other files in the project (such as model_trainer.py, data_generator.py, notebooks, etc.) exist only for development purposes — for training or regenerating the model if needed in the future (e.g., if the dataset changes or something breaks).

So in production, the backend does not train or modify the model. It simply loads it and returns predictions based on user input.


## 🔌 API Endpoints (proposed)

### 1. `POST /register`
Create a user.

**Request**
```json
{
  "name": "Oksana",
  "email": "oksana@example.com",
  "gender": "Female",
  "industry": "Tech",
  "age": 35
}
```

---

### 2. `POST /login`
Authenticate user (JWT or cookie-based).

---

### 3. `POST /groups`
Create a group.

**Request**
```json
{
  "group_name": "Petro's Wedding",
  "group_type": "Wedding"
}
```

---

### 4. `POST /groups/{id}/invite`
Invite users by email or ID.

---

### 5. `GET /groups/{id}/recommendations`
Return gift recommendations for the group.
Returns top 3 gifts using trained model.

**Response**
```json
{
  "group": "Wedding",
  "recommended_gifts": [
    {"gift": "Indoor Plant", "score": 0.32},
    {"gift": "Wine Glass Set", "score": 0.25},
    {"gift": "Smart Watch", "score": 0.21}
  ]
}
```

---

## 🗂️ Notes for Backend Integration

- Model files should be loaded once on app start.
- Use `joblib.load("wishlist_model.pkl")`
- Transform input features using saved `encoder.pkl`.
- Data passed to prediction must be preprocessed (OneHotEncoded).
- If no model match found, fallback to:
```sql
SELECT gift, COUNT(*) FROM historical_data WHERE group = 'Wedding' GROUP BY gift ORDER BY COUNT(*) DESC LIMIT 3;
```

---

## 🧪 Extras (Optional):
- `GET /groups/{id}/history` – previous user picks
- `DELETE /groups/{id}` – delete a group
- `POST /groups/{id}/submit-choice` – submit a chosen gift
