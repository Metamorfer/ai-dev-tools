# 06 — Testing Assistant

> **Configure an AI agent that reads your source code and writes PHPUnit (backend) and Playwright / Vitest (frontend) tests — complete with fixtures, factories, and edge cases.**

---

## Table of Contents

1. [Overview](#1-overview)
2. [Required Servers](#2-required-servers)
3. [Configuration](#3-configuration)
4. [Testing System Prompt](#4-testing-system-prompt)
5. [Backend Testing with PHPUnit](#5-backend-testing-with-phpunit)
6. [Frontend Unit Testing with Vitest](#6-frontend-unit-testing-with-vitest)
7. [Frontend E2E Testing with Playwright](#7-frontend-e2e-testing-with-playwright)
8. [Test-Driven Development Workflow](#8-test-driven-development-workflow)
9. [Generating Test Data and Factories](#9-generating-test-data-and-factories)
10. [Example Sessions](#10-example-sessions)

---

## 1. Overview

The testing assistant is an AI agent that can:

- **Analyze** your source code and understand what it does
- **Generate** unit, integration, and E2E tests with proper structure
- **Run** the test suite and fix failing tests
- **Identify** missing test coverage
- **Write factories and fixtures** for test data

It doesn't generate boilerplate tests — it reads your actual code, understands your patterns (model factories, test base classes, feature test structure), and writes tests that match the style and conventions of your existing test suite.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Testing Assistant Agent                      │
│                                                                   │
│  1. Read source file    →  Understand what the class does        │
│  2. Read existing tests →  Learn your test style and patterns    │
│  3. Read factories      →  Know how to create test data          │
│  4. Generate new tests  →  Write matching the existing style     │
│  5. Run tests           →  Verify the generated tests pass       │
│  6. Fix failures        →  Iterate until green                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Required Servers

| Server | Role in Testing Workflow |
|--------|------------------------|
| **Filesystem** | Read source files, read existing tests, write new test files |
| **Desktop Commander** | Run `phpunit`, `vitest`, `playwright`, `composer`, `npm` |
| **Git** (optional) | Find recently changed files that need tests |

No additional specialized servers are required — the testing workflow is primarily about reading code, generating tests, and running them.

---

## 3. Configuration

Save as `.vscode/mcp.json` in your project root:

```json
{
  "servers": {

    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Projects\\my-project"
      ]
    },

    "desktop-commander": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@wonderwhy-er/desktop-commander"]
    }

  }
}
```

---

## 4. Testing System Prompt

Add this to your AI client's custom instructions when working on tests:

```
You are a senior software engineer specializing in test-driven development.

When asked to write tests:
1. ALWAYS read the source file you are testing first
2. ALWAYS read at least 2 existing test files in the same test directory 
   to understand the team's testing style and conventions
3. Look for existing model factories and use them in your tests
4. Follow the Arrange-Act-Assert (AAA) pattern
5. Write descriptive test method names that document the expected behavior
   (e.g., test_returns_404_when_user_is_not_found, 
          it_calculates_discount_correctly_for_premium_users)
6. Cover: happy path, edge cases, and error/exception paths
7. After writing tests, RUN them to verify they pass before presenting them
8. If tests fail, diagnose and fix before finishing

For PHPUnit tests:
- Use Laravel's RefreshDatabase trait for database tests
- Use model factories for creating test data
- Prefer feature tests for API endpoints, unit tests for pure business logic
- Mock external services (Stripe, email, etc.) — never call real APIs in tests

For Vitest tests:
- Use vue-test-utils for component tests
- Mock Pinia stores and API calls with vi.mock()
- Test component behavior, not implementation details

For Playwright tests:
- Use the Page Object Model pattern
- Use data-testid attributes for stable selectors
- Never use CSS class or element tag selectors (they break on refactoring)
```

---

## 5. Backend Testing with PHPUnit

### 5.1 Feature Test (API Endpoint)

**Prompt:**
```
Write a feature test for the POST /api/orders endpoint in 
src/Http/Controllers/OrderController.php.
Read the controller and the existing tests in tests/Feature/Order/ first.
Run the tests after writing them.
```

**AI workflow:**
1. `read_file("src/Http/Controllers/OrderController.php")`
2. `list_directory("tests/Feature/Order/")`
3. `read_file("tests/Feature/Order/OrderListTest.php")` — learns existing style
4. `read_file("database/factories/OrderFactory.php")` — learns factory structure
5. Generates the test file
6. `write_file("tests/Feature/Order/CreateOrderTest.php", content)`
7. `execute_command("./vendor/bin/phpunit tests/Feature/Order/CreateOrderTest.php --verbose")`
8. Fixes any failures

**Generated test (example output):**

```php
<?php

namespace Tests\Feature\Order;

use App\Models\Order;
use App\Models\Product;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class CreateOrderTest extends TestCase
{
    use RefreshDatabase;

    private User $user;

    protected function setUp(): void
    {
        parent::setUp();
        $this->user = User::factory()->create();
    }

    /** @test */
    public function it_creates_an_order_with_valid_data(): void
    {
        // Arrange
        $product = Product::factory()->create(['price' => 2999, 'stock' => 10]);

        $payload = [
            'items' => [
                ['product_id' => $product->id, 'quantity' => 2],
            ],
            'shipping_address' => [
                'street'  => '123 Main St',
                'city'    => 'Sofia',
                'country' => 'BG',
                'zip'     => '1000',
            ],
        ];

        // Act
        $response = $this->actingAs($this->user)
            ->postJson('/api/orders', $payload);

        // Assert
        $response->assertStatus(201)
            ->assertJsonStructure([
                'data' => ['id', 'total', 'status', 'items', 'created_at'],
            ])
            ->assertJsonPath('data.status', 'pending')
            ->assertJsonPath('data.total', 5998); // 2 × 2999

        $this->assertDatabaseHas('orders', [
            'user_id' => $this->user->id,
            'status'  => 'pending',
            'total'   => 5998,
        ]);

        $this->assertEquals(8, $product->fresh()->stock); // 10 - 2
    }

    /** @test */
    public function it_returns_422_when_product_is_out_of_stock(): void
    {
        // Arrange
        $product = Product::factory()->create(['stock' => 0]);

        $payload = [
            'items' => [['product_id' => $product->id, 'quantity' => 1]],
            'shipping_address' => $this->validShippingAddress(),
        ];

        // Act
        $response = $this->actingAs($this->user)
            ->postJson('/api/orders', $payload);

        // Assert
        $response->assertStatus(422)
            ->assertJsonValidationErrors(['items.0.quantity']);
    }

    /** @test */
    public function it_returns_401_for_unauthenticated_requests(): void
    {
        $response = $this->postJson('/api/orders', []);
        $response->assertStatus(401);
    }

    /** @test */
    public function it_returns_404_when_product_does_not_exist(): void
    {
        $payload = [
            'items' => [['product_id' => 99999, 'quantity' => 1]],
            'shipping_address' => $this->validShippingAddress(),
        ];

        $response = $this->actingAs($this->user)
            ->postJson('/api/orders', $payload);

        $response->assertStatus(422);
    }

    private function validShippingAddress(): array
    {
        return [
            'street'  => '123 Main St',
            'city'    => 'Sofia',
            'country' => 'BG',
            'zip'     => '1000',
        ];
    }
}
```

### 5.2 Unit Test (Service Class)

**Prompt:**
```
Write unit tests for the DiscountCalculatorService in 
src/Services/DiscountCalculatorService.php.
Mock any dependencies. Cover all edge cases.
```

**Generated test (example output):**

```php
<?php

namespace Tests\Unit\Services;

use App\DTOs\CartDTO;
use App\Models\PromoCode;
use App\Services\DiscountCalculatorService;
use PHPUnit\Framework\TestCase;

class DiscountCalculatorServiceTest extends TestCase
{
    private DiscountCalculatorService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new DiscountCalculatorService();
    }

    /** @test */
    public function it_applies_percentage_discount_correctly(): void
    {
        $cart  = new CartDTO(subtotal: 10000); // 100.00 in cents
        $promo = new PromoCode(['type' => 'percentage', 'value' => 20]);

        $discount = $this->service->calculate($cart, $promo);

        $this->assertEquals(2000, $discount); // 20% of 100.00 = 20.00
    }

    /** @test */
    public function it_applies_fixed_discount_correctly(): void
    {
        $cart  = new CartDTO(subtotal: 10000);
        $promo = new PromoCode(['type' => 'fixed', 'value' => 1500]);

        $discount = $this->service->calculate($cart, $promo);

        $this->assertEquals(1500, $discount);
    }

    /** @test */
    public function it_does_not_return_negative_discount_when_fixed_exceeds_subtotal(): void
    {
        $cart  = new CartDTO(subtotal: 500); // 5.00
        $promo = new PromoCode(['type' => 'fixed', 'value' => 1500]); // 15.00

        $discount = $this->service->calculate($cart, $promo);

        $this->assertEquals(500, $discount); // Cannot discount more than cart total
    }

    /** @test */
    public function it_returns_zero_discount_for_null_promo_code(): void
    {
        $cart = new CartDTO(subtotal: 10000);

        $discount = $this->service->calculate($cart, null);

        $this->assertEquals(0, $discount);
    }

    /** @test */
    public function it_caps_percentage_discount_at_maximum_value(): void
    {
        // PromoCode with percentage 50% but max cap of 30.00
        $cart  = new CartDTO(subtotal: 20000); // 200.00
        $promo = new PromoCode(['type' => 'percentage', 'value' => 50, 'max_discount' => 3000]);

        $discount = $this->service->calculate($cart, $promo);

        $this->assertEquals(3000, $discount); // 50% would be 100.00 but capped at 30.00
    }
}
```

---

## 6. Frontend Unit Testing with Vitest

### 6.1 Vue Component Test

**Prompt:**
```
Write Vitest tests for the ProductCard component in 
src/components/ProductCard.vue.
Check the existing component tests in src/components/__tests__/ for style.
```

**Generated test (example output):**

```typescript
// src/components/__tests__/ProductCard.test.ts
import { describe, it, expect, vi } from 'vitest'
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import ProductCard from '../ProductCard.vue'

const mockProduct = {
  id: 1,
  name: 'Wireless Headphones',
  price: 4999,           // in cents
  stock: 5,
  imageUrl: '/images/headphones.jpg',
  rating: 4.2,
}

describe('ProductCard', () => {

  it('renders product name and formatted price', () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct },
    })

    expect(wrapper.find('[data-testid="product-name"]').text())
      .toBe('Wireless Headphones')
    expect(wrapper.find('[data-testid="product-price"]').text())
      .toBe('$49.99')
  })

  it('shows "Add to Cart" button when product is in stock', () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct },
    })

    const button = wrapper.find('[data-testid="add-to-cart-btn"]')
    expect(button.exists()).toBe(true)
    expect(button.attributes('disabled')).toBeUndefined()
  })

  it('shows disabled "Out of Stock" button when stock is 0', () => {
    const outOfStockProduct = { ...mockProduct, stock: 0 }
    const wrapper = mount(ProductCard, {
      props: { product: outOfStockProduct },
    })

    const button = wrapper.find('[data-testid="add-to-cart-btn"]')
    expect(button.text()).toBe('Out of Stock')
    expect(button.attributes('disabled')).toBeDefined()
  })

  it('emits add-to-cart event with product id when button is clicked', async () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct },
      global: { plugins: [createTestingPinia()] },
    })

    await wrapper.find('[data-testid="add-to-cart-btn"]').trigger('click')

    expect(wrapper.emitted('add-to-cart')).toHaveLength(1)
    expect(wrapper.emitted('add-to-cart')![0]).toEqual([mockProduct.id])
  })

  it('displays the product rating as a numeric value', () => {
    const wrapper = mount(ProductCard, {
      props: { product: mockProduct },
    })

    expect(wrapper.find('[data-testid="product-rating"]').text())
      .toContain('4.2')
  })

})
```

### 6.2 Pinia Store Test

**Prompt:**
```
Write tests for the cart store in src/stores/cartStore.ts.
```

**Generated test (example output):**

```typescript
// src/stores/__tests__/cartStore.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from '../cartStore'

describe('cartStore', () => {

  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('starts with an empty cart', () => {
    const cart = useCartStore()
    expect(cart.items).toHaveLength(0)
    expect(cart.total).toBe(0)
  })

  it('adds an item to the cart', () => {
    const cart = useCartStore()
    cart.addItem({ id: 1, name: 'Headphones', price: 4999, quantity: 1 })

    expect(cart.items).toHaveLength(1)
    expect(cart.total).toBe(4999)
  })

  it('increments quantity when the same item is added twice', () => {
    const cart = useCartStore()
    cart.addItem({ id: 1, name: 'Headphones', price: 4999, quantity: 1 })
    cart.addItem({ id: 1, name: 'Headphones', price: 4999, quantity: 1 })

    expect(cart.items).toHaveLength(1)
    expect(cart.items[0].quantity).toBe(2)
    expect(cart.total).toBe(9998)
  })

  it('removes an item from the cart', () => {
    const cart = useCartStore()
    cart.addItem({ id: 1, name: 'Headphones', price: 4999, quantity: 1 })
    cart.removeItem(1)

    expect(cart.items).toHaveLength(0)
  })

  it('clears the entire cart', () => {
    const cart = useCartStore()
    cart.addItem({ id: 1, name: 'Headphones', price: 4999, quantity: 2 })
    cart.addItem({ id: 2, name: 'Keyboard', price: 8999, quantity: 1 })
    cart.clearCart()

    expect(cart.items).toHaveLength(0)
    expect(cart.total).toBe(0)
  })

})
```

---

## 7. Frontend E2E Testing with Playwright

### 7.1 Setup Check

**Prompt:**
```
Check if Playwright is installed and configured in the project. 
If not, show me how to set it up.
```

**AI will:**
1. `read_file("package.json")` — check for `@playwright/test` dependency
2. `list_directory(".")` — check for `playwright.config.ts`
3. If missing: `execute_command("npm init playwright@latest")`

### 7.2 Checkout Flow E2E Test

**Prompt:**
```
Write a Playwright E2E test for the checkout flow:
1. User logs in
2. Adds a product to cart
3. Proceeds to checkout
4. Fills in shipping details
5. Confirms the order

Read the existing E2E tests in tests/e2e/ first.
Use the Page Object Model pattern.
```

**Generated Page Object (example output):**

```typescript
// tests/e2e/pages/CheckoutPage.ts
import { Page, Locator } from '@playwright/test'

export class CheckoutPage {
  readonly page: Page
  readonly shippingForm: Locator
  readonly streetInput: Locator
  readonly cityInput: Locator
  readonly zipInput: Locator
  readonly confirmOrderButton: Locator
  readonly orderSuccessMessage: Locator

  constructor(page: Page) {
    this.page           = page
    this.shippingForm   = page.getByTestId('shipping-form')
    this.streetInput    = page.getByTestId('shipping-street')
    this.cityInput      = page.getByTestId('shipping-city')
    this.zipInput       = page.getByTestId('shipping-zip')
    this.confirmOrderButton  = page.getByTestId('confirm-order-btn')
    this.orderSuccessMessage = page.getByTestId('order-success-message')
  }

  async fillShippingDetails(details: {
    street: string
    city: string
    zip: string
  }) {
    await this.streetInput.fill(details.street)
    await this.cityInput.fill(details.city)
    await this.zipInput.fill(details.zip)
  }

  async confirmOrder() {
    await this.confirmOrderButton.click()
    await this.orderSuccessMessage.waitFor({ state: 'visible' })
  }
}
```

**Generated E2E Test (example output):**

```typescript
// tests/e2e/checkout.spec.ts
import { test, expect } from '@playwright/test'
import { LoginPage }    from './pages/LoginPage'
import { ProductPage }  from './pages/ProductPage'
import { CartPage }     from './pages/CartPage'
import { CheckoutPage } from './pages/CheckoutPage'

test.describe('Checkout Flow', () => {

  test.beforeEach(async ({ page }) => {
    // Use a pre-seeded test account (never a real production account)
    const loginPage = new LoginPage(page)
    await loginPage.goto()
    await loginPage.login('test@example.com', 'password')
    await expect(page).toHaveURL('/dashboard')
  })

  test('user can complete a full checkout', async ({ page }) => {
    // Arrange: navigate to a product
    const productPage = new ProductPage(page)
    await productPage.goto(1) // product ID 1

    // Act: add to cart
    await productPage.addToCart()

    // Navigate to cart
    const cartPage = new CartPage(page)
    await cartPage.goto()
    await expect(cartPage.items).toHaveCount(1)

    // Proceed to checkout
    await cartPage.proceedToCheckout()

    // Fill shipping
    const checkoutPage = new CheckoutPage(page)
    await checkoutPage.fillShippingDetails({
      street: '123 Test Street',
      city: 'Sofia',
      zip: '1000',
    })

    // Confirm order
    await checkoutPage.confirmOrder()

    // Assert
    await expect(checkoutPage.orderSuccessMessage).toBeVisible()
    await expect(page).toHaveURL(/\/orders\/\d+\/confirmation/)
  })

  test('checkout is blocked for unauthenticated users', async ({ page }) => {
    // Sign out first
    await page.goto('/logout')

    // Try to access checkout directly
    await page.goto('/checkout')

    // Should redirect to login
    await expect(page).toHaveURL('/login')
  })

})
```

---

## 8. Test-Driven Development Workflow

TDD with an AI assistant means the AI writes the test *before* (or alongside) writing the implementation:

```
User: I need a PromoCodeValidator service that checks:
      1. The promo code exists in the database
      2. It hasn't expired (expires_at > now)
      3. It hasn't exceeded its usage_limit
      4. It's valid for the given user (not single-use codes already used by this user)
      
      Write the tests first, then implement the service.
```

**AI workflow:**
1. `read_file("src/Services/")` — understand existing service patterns
2. `read_file("database/migrations/")` — understand promo_codes table structure
3. Writes `tests/Unit/Services/PromoCodeValidatorTest.php` (all tests RED)
4. `execute_command("./vendor/bin/phpunit tests/Unit/Services/PromoCodeValidatorTest.php")`  
   → 4 tests FAILED (class doesn't exist yet) — as expected in TDD
5. Writes `src/Services/PromoCodeValidator.php` to make all tests GREEN
6. `execute_command("./vendor/bin/phpunit tests/Unit/Services/PromoCodeValidatorTest.php")`  
   → 4 tests PASSED ✅

---

## 9. Generating Test Data and Factories

### Generating a Model Factory

**Prompt:**
```
Generate a Laravel model factory for the Order model.
Read the Order model and the orders migration to understand the schema.
Follow the style of existing factories in database/factories/.
```

**Generated factory (example output):**

```php
<?php

namespace Database\Factories;

use App\Models\Order;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class OrderFactory extends Factory
{
    protected $model = Order::class;

    public function definition(): array
    {
        return [
            'user_id'          => User::factory(),
            'status'           => $this->faker->randomElement(['pending', 'processing', 'shipped', 'delivered', 'cancelled']),
            'subtotal'         => $this->faker->numberBetween(1000, 50000),
            'discount'         => 0,
            'shipping_cost'    => $this->faker->randomElement([0, 499, 999]),
            'total'            => fn (array $attrs) => $attrs['subtotal'] + $attrs['shipping_cost'] - $attrs['discount'],
            'shipping_address' => [
                'street'  => $this->faker->streetAddress(),
                'city'    => $this->faker->city(),
                'country' => $this->faker->countryCode(),
                'zip'     => $this->faker->postcode(),
            ],
            'notes'            => $this->faker->optional(0.2)->sentence(),
        ];
    }

    // Named states for common test scenarios

    public function pending(): static
    {
        return $this->state(['status' => 'pending']);
    }

    public function delivered(): static
    {
        return $this->state(['status' => 'delivered']);
    }

    public function cancelled(): static
    {
        return $this->state(['status' => 'cancelled']);
    }

    public function withDiscount(int $discountCents): static
    {
        return $this->state(fn (array $attrs) => [
            'discount' => $discountCents,
            'total'    => $attrs['subtotal'] + $attrs['shipping_cost'] - $discountCents,
        ]);
    }
}
```

---

## 10. Example Sessions

### Identifying Test Coverage Gaps

```
User: Find all PHP files in src/Services/ that don't have corresponding test files.

AI:   [list_directory("src/Services/")]
      → 12 service files found

      [list_directory("tests/Unit/Services/")]
      → 7 test files found

      [Compares file names]

      The following services have no unit tests:
      - src/Services/DiscountCalculatorService.php
      - src/Services/TaxCalculationService.php
      - src/Services/ShippingRateService.php
      - src/Services/PromoCodeValidator.php
      - src/Services/OrderExportService.php

      Would you like me to generate tests for all of them?
```

### Running Full Suite and Fixing Failures

```
User: Run the full test suite and fix any failures.

AI:   [execute_command("./vendor/bin/phpunit --stop-on-failure")]
      → 3 failures found

      Failure 1: UserControllerTest — expected 200, got 500
      [read_file("src/Controllers/UserController.php")]
      [read_file("tests/Feature/UserControllerTest.php")]
      → Root cause: missing null check on $user->profile
      [edit_file("src/Controllers/UserController.php", ...)]

      Failure 2: OrderTest — column 'shipping_fee' not found
      [list_directory("database/migrations/")]
      → Migration renamed column to 'shipping_cost' — test uses old name
      [edit_file("tests/Feature/Order/OrderTest.php", ...)]

      Failure 3: DiscountTest — assertion mismatch
      → Logic error in test, not in implementation
      [edit_file("tests/Unit/DiscountTest.php", ...)]

      [execute_command("./vendor/bin/phpunit")]
      → Tests: 147 passed ✅

      All 3 failures fixed. Root causes:
      1. Null pointer in UserController (fixed with null-safe operator)
      2. Column rename not reflected in test (updated test assertion)
      3. Wrong expected value in DiscountTest (corrected the math)
```

---

**Next:** [07 — AI Agents →](./07-ai-agents.md)  
**Prev:** [05 — Architecture Consultant ←](./05-architecture-consultant.md)

