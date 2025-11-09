def discount_price(original_price, discount_percent):
    discount_amount = original_price * (discount_percent / 100)
    final_price = original_price - discount_amount
    return final_price

if __name__ == "__main__":
    price = 250
    discount = 20
    print(f"Final price after {discount}% discount: {discount_price(price, discount)}")
