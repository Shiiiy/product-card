# Product Card Component

## Overview
This repository contains a Product Card Component designed for online stores. The component displays product details including images, prices, and buy buttons, while also allowing users to select sizes. The component is responsive and can accommodate three products in a row, optimizing usability across various devices.

## Features
- **Images**: Each product card showcases product images to provide a visual representation.
- **Prices**: Clear display of product prices for easy reference.
- **Buy Buttons**: Action buttons for users to purchase products directly from the card.
- **Size Selection**: Options for users to select preferred sizes before adding to cart.
- **Responsive Design**: A grid layout that adjusts to maintain three products in a row on larger screens while adapting to smaller devices.

## Usage
Integrate the Product Card Component into your online store by following these steps:
1. Import the component into your project.
2. Pass the necessary props such as image URL, price, size options, and any other relevant details.
3. Customize styles as needed to fit your store’s theme.

## Installation
```bash
npm install product-card
```

## Example
```javascript
<ProductCard
  image="url_to_product_image"
  price="$29.99"
  sizes={['S', 'M', 'L', 'XL']}
  onBuyClick={handleBuy}
/>
```

## Contribution
We welcome contributions to enhance the Product Card Component. To get started, fork the repository, make your changes, and submit a pull request.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Contact
For questions or support, please reach out to [support@example.com](mailto:support@example.com) or open an issue in the repository.