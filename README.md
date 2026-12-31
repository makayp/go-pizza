# Go Pizza

Go Pizza is a web application designed to make ordering pizza simple and enjoyable. Built with React.js + Vite, Tailwind CSS, React Router, and Redux, this application provides a seamless user experience for browsing, customizing, and ordering pizzas.

## Features

- **Browse Pizzas**: View a variety of pizzas available for order.
- **Add To Cart**: Add pizzas to your cart and manage your order before checkout.
- **Order Management**: View order details and delivery status.
- **Responsive Design**: Works seamlessly on desktops, tablets, and mobile devices.

## Tech Stack

- **React.js**: A JavaScript library for building user interfaces.
- **Tailwind CSS**: A utility-first CSS framework for styling.
- **React Router**: A collection of navigational components for React applications.
- **Redux**: A state management library for JavaScript apps.

## Live Demo

[Try Go Pizza](https://gopizza.emmanuelp.dev/)

## Installation and Setup

To run the application locally, follow these steps:

1. Clone the repository:

    ```bash
    git clone https://github.com/makayp/go-pizza.git
    ```

2. Navigate to the project directory:

    ```bash
    cd go-pizza
    ```

3. Install the dependencies:

    ```bash
    npm install
    ```

4. Start the development server:

    ```bash
    npm run dev
    ```

5. Open your browser and visit:

    ```bash
    http://localhost:5173
    ```

## Deployment

Vercel deploys this site from the `main` branch. To deploy your own copy, fork the repository and import it into Vercel as a Vite project. Use `npm run build` as the build command and `dist` as the output directory.

Keep `vercel.json` in the project root so direct links such as `/menu` work when the page is refreshed.
