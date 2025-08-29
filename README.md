# BFHL API

A simple Express.js API for classifying and processing input data.

## Features

- Accepts input as a JSON array or comma-separated string.
- Classifies input into odd numbers, even numbers, alphabets, and special characters.
- Computes the sum of all numbers.
- Generates a concatenated string from all letters (reversed, alternating caps).
- Provides both HTML and JSON responses.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)
- npm (comes with Node.js)

### Installation

1. Clone or download this repository.
2. Install dependencies:

   ```sh
   npm install
   ```

### Running the Server

Start the server with:

```sh
node index.js
```

The server will run on [http://localhost:3000](http://localhost:3000) by default.

## API Endpoints

### `GET /`

Displays a simple HTML form for testing the API.

### `POST /bfhl`

Accepts input data via the `data` field (JSON or form):

- **JSON Example:**
  ```json
  {
    "data": ["a", "1", "334", "4", "R", "$"]
  }
  ```
- **Form Example:**
  ```
  data=a,1,334,4,R,$
  ```

Returns a response with:

- `is_success`
- `user_id`
- `email`
- `roll_number`
- `odd_numbers`
- `even_numbers`
- `alphabets`
- `special_characters`
- `sum`
- `concat_string`

### `GET /bfhl`

Returns a message describing the API usage.

## Example Response

```json
{
  "is_success": true,
  "user_id": "john_doe_17091999",
  "email": "john@xyz.com",
  "roll_number": "ABCD123",
  "odd_numbers": ["1"],
  "even_numbers": ["334", "4"],
  "alphabets": ["A", "R"],
  "special_characters": ["$"],
  "sum": "339",
  "concat_string": "Ra"
}
```

## License

ISC

---

For any questions,contact: snehbhagat12@gmail.com
