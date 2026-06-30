**BCM Engineering Department Coding Guidelines**

---

**Table of Contents**

1. [Setup and Environment](#1-setup-and-environment)
2. [Deployment Process](#2-deployment-process)
3. [Coding Standards and Best Practices](#3-coding-standards-and-best-practices)
4. [Git Workflow and Version Control](#4-git-workflow-and-version-control)
5. [Testing and Quality Assurance](#5-testing-and-quality-assurance)
6. [Accessibility](#6-accessibility)
7. [Internationalization (i18n)](#7-internationalization-i18n)
8. [Styling Guidelines](#8-styling-guidelines)
9. [Security Best Practices](#9-security-best-practices)
10. [Error Handling and Logging](#10-error-handling-and-logging)

---

### **1. Setup and Environment**

#### **Local Development Setup**

- Supported OS (macOS 13+, Ubuntu 22.04+, Windows 10+)
- Core toolchain (Node.js LTS with nvm use for multiple versions, PHP 8.1+, Docker Desktop)
- **Contact the Team Lead**:
  - For setting up the local environment, reach out to the team lead. This ensures a consistent environment setup and avoids unnecessary misconfigurations.

**Why?** Because setting up your dev environment wrong is like assembling IKEA furniture without instructions—it’ll work... eventually, but not the way you want.

---

### **2. Deployment Process**

1. **Local Development**:
   - Build and test locally using the provided setup.
   - Use [Prettier](https://prettier.io/) and [ESLint](https://eslint.org/) to ensure code quality. (Your code should shine brighter than your future!)
   - Test all new features locally with various user scenarios.

2. **Development Server**:
   - Push your branch to the development repository.
   - Deploy changes to the dev environment using CI/CD pipelines. Automation for the win!
   - Test thoroughly on the dev setup. Don’t make the dev server cry.

3. **Staging and Production**:
   - Submit a PR to the `staging` branch after thorough local and dev testing.
   - Ensure all checkboxes in the PR template are checked and confirmed. Yes, all of them. If it says "Read the guide," actually read it.
   - Test on the staging server. Only approved changes are merged into the `main` branch for production.
   - Staging to production deployments requires QA greenlight, product owner approval and engineering team lead approval.

   **Remember**: Never deploy untested or unstable code to staging or production. A bug in production is like a bad haircut—it’s hard to hide and everyone notices.

---

### **3. Coding Standards and Best Practices**

#### **Mobile-First Development**

- Always design and code with mobile-first principles. Because your users don’t carry desktops in their pockets.
- Start with the smallest screen size and scale up using media queries:

  ```scss
  .example {
    font-size: 16px;

    @media (min-width: 768px) {
      font-size: 18px;
    }
  }
  ```

#### **Avoid Using jQuery**

- Use modern JavaScript and native browser APIs instead of relying on jQuery. (It’s 2025—jQuery is like carrying a flip phone in the age of smartphones.)

  ```javascript
  // Avoid:
  $("#element").addClass("active");

  // Prefer:
  document.querySelector("#element").classList.add("active");
  ```

#### **JavaScript Guidelines**

- Follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) for consistent and maintainable code.
- Use descriptive names for variables and functions. Your future self will thank you.

  ```javascript
  // Avoid:
  let x = 10;

  // Prefer:
  let userCount = 10;
  ```

- Modularize code using ES Modules:

  ```javascript
  import calculateTotal from "./utils/calculateTotal.js";

  const total = calculateTotal(cartItems);
  console.log(`Cart total: ${total}`);
  ```

#### **PHP Guidelines for WordPress**

- Adhere to the [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/) for consistent formatting and practices.
- Use WordPress core functions. The core team made them for a reason.

  ```php
  // Avoid:
  echo htmlspecialchars($user_input);

  // Prefer:
  echo esc_html($user_input);
  ```

- Always escape output:
  ```php
  function bcm_display_title($title) {
    return esc_html($title);
  }
  ```
- Use [WordPress VIP Coding Standards](https://github.com/Automattic/VIP-Coding-Standards) to ensure enterprise-grade security and performance.

#### **Multisite Considerations**

- Always test your code on a multisite setup when applicable.
- Use functions like `is_multisite()` and `get_sites()` to handle network-wide functionality:
  ```php
  if ( is_multisite() ) {
      $sites = get_sites();
      foreach ( $sites as $site ) {
          switch_to_blog( $site->blog_id );
          // Perform site-specific logic
          restore_current_blog();
      }
  }
  ```

**Golden Rule**: Your code should be clean enough that someone else can look at it without cursing your name.

---

### **4. Git Workflow and Version Control**

#### **Branching Strategy**

- Follow [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) with the following branch types:
  - `main`: Stable production-ready code.
  - `develop`: Latest development changes.
  - `feature/{dev-initials}-{feature-name}`: Individual feature branches. Example: `feature/sa-mobile-menu`.
  - `hotfix/{dev-initials}-{hotfix-name}`: Urgent fixes for production.

**Why dev initials?** So we can lovingly blame the right person when something breaks.

#### **Commit Messages**

- Format: `type(scope): description` (e.g., `feat(header): add mobile navigation`).
- Use the following types:
  - `feat`: New feature.
  - `fix`: Bug fix.
  - `chore`: Maintenance tasks.
  - `docs`: Documentation updates.
  - `refactor`: Code refactoring.
  - `test`: Testing-related updates.

#### **Pull Requests (PRs)**

- Ensure all PR template checkboxes are confirmed before submission.
- Include clear titles, linked issue numbers, and detailed descriptions.
- All PRs must be reviewed and approved before merging.

**Checklist Reminder**: Unchecked boxes are a sign of unchecked code. Don’t skip them.

---

### **5. Testing and Quality Assurance**

#### **JavaScript Testing**

- Write unit tests with Jest:

  ```javascript
  import addNumbers from "./addNumbers";

  test("adds two numbers", () => {
    expect(addNumbers(2, 3)).toBe(5);
  });
  ```

#### **PHP Testing**

- Write PHPUnit tests for WordPress:
  ```php
  class BCM_Custom_Test extends WP_UnitTestCase {
    public function test_sample() {
      $this->assertTrue(true);
    }
  }
  ```

#### **Performance Optimization**

- Refer to [10up Engineering Best Practices](https://10up.github.io/Engineering-Best-Practices/) for performance tips.
- **Minimize DOM Manipulations**: Batch DOM updates to reduce layout thrashing.
- **Asynchronous Loading**: Use `async` or `defer` for scripts to avoid blocking rendering.
- **Image Optimization**: Use lazy loading and modern formats like WebP where possible.
- **Code Splitting**: Split JavaScript into smaller modules to improve loading times.

**Reminder**: Always test locally, on the dev server, and in staging to catch issues before they go live. Bugs love to hide in plain sight.

---

### **6. Accessibility**

- **ARIA Roles**:
  - Use ARIA attributes to enhance usability for assistive technologies.
  ```html
  <button aria-label="Close modal">&times;</button>
  ```
- **Focus Management**:
  - Ensure modal dialogs return focus to the trigger element after closing.
- **Color Contrast**:
  - Use tools like [Lighthouse](https://developers.google.com/web/tools/lighthouse) to ensure adequate contrast ratios for text and UI elements.
- **Keyboard Navigation**:
  - Ensure all interactive elements are accessible via keyboard and have focus styles.

**Remember**: Accessibility isn’t a feature; it’s a requirement. Build for everyone.

---

### **7. Internationalization (i18n)**

- Always use translation functions for strings:
  ```php
  echo esc_html__('Welcome to BCM Engineering!', 'bcm-textdomain');
  ```
- Include context for ambiguous strings using `_x()`:
  ```php
  _x('Post', 'noun', 'bcm-textdomain');
  ```
- Test translations thoroughly in multiple languages.

**Why it matters**: Your audience is global. Speak their language (literally).

---

### **8. Styling Guidelines**

#### **CSS/SCSS Best Practices**

- Use the BEM (Block Element Modifier) methodology for class naming.
  ```scss
  .button {
    &--primary {
      background-color: blue;
    }
  }
  ```
- Structure styles modularly (base, components, utilities).
- Use variables and mixins for consistency.

  ```scss
  $primary-color: #0073aa;

  .button {
    color: $primary-color;
  }
  ```

#### **Responsive Design**

- Use mobile-first breakpoints:

  ```scss
  .container {
    padding: 16px;

    @media (min-width: 768px) {
      padding: 24px;
    }
  }
  ```

---

### **9. Security Best Practices**

Security is everyone's responsibility. A WordPress site is a frequent target—code accordingly.

#### **Sanitize Input, Escape Output**

These are two separate operations. Never confuse them.

- **Sanitize** when data comes *in* (saving to the database, processing user input):
  ```php
  $user_name = sanitize_text_field( $_POST['user_name'] );
  $email     = sanitize_email( $_POST['email'] );
  ```

- **Escape** when data goes *out* (rendering to the browser):
  ```php
  echo esc_html( $user_name );
  echo esc_url( get_permalink() );
  echo esc_attr( $some_attribute );
  echo wp_kses_post( $rich_text_content ); // for HTML content
  ```

#### **Prevent SQL Injection**

Never concatenate user input into SQL queries. Always use `$wpdb->prepare()`:

```php
// Avoid:
$results = $wpdb->get_results( "SELECT * FROM {$wpdb->posts} WHERE ID = " . $_GET['id'] );

// Prefer:
$results = $wpdb->get_results(
    $wpdb->prepare( "SELECT * FROM {$wpdb->posts} WHERE ID = %d", intval( $_GET['id'] ) )
);
```

#### **Nonces for CSRF Protection**

Use WordPress nonces to verify that form submissions and AJAX requests originate from your own site:

```php
// Generate a nonce in your form:
wp_nonce_field( 'bcm_save_settings', 'bcm_nonce' );

// Verify it on submission:
if ( ! isset( $_POST['bcm_nonce'] ) || ! wp_verify_nonce( $_POST['bcm_nonce'], 'bcm_save_settings' ) ) {
    wp_die( 'Security check failed.' );
}
```

For AJAX requests, pass the nonce via `wp_localize_script()` and verify with `check_ajax_referer()`.

#### **Capability and Permission Checks**

Always verify the current user has permission before performing privileged operations:

```php
if ( ! current_user_can( 'manage_options' ) ) {
    wp_die( esc_html__( 'You do not have permission to do this.', 'bcm-textdomain' ) );
}
```

Use the most specific capability for the action (`edit_post`, `publish_posts`, etc.) rather than defaulting to `manage_options` for everything.

#### **JavaScript / Frontend Security**

- Never insert raw user-controlled strings into the DOM with `innerHTML`. Use `textContent` or proper escaping:
  ```javascript
  // Avoid:
  element.innerHTML = userInput;

  // Prefer:
  element.textContent = userInput;
  ```
- When rendering server data in JavaScript, use `wp_json_encode()` on the PHP side and `wp_localize_script()` rather than echoing values into `<script>` blocks manually.
- Enforce a Content Security Policy (CSP) header at the server level to limit script execution to trusted origins.

**Remember**: The best security bug is the one you never write. Review the [WordPress Security Codex](https://developer.wordpress.org/apis/security/) for the full reference.

---

### **10. Error Handling and Logging**

Unhandled errors and silent failures make debugging a nightmare. Handle errors explicitly, log meaningfully, and never swallow exceptions.

#### **PHP Error Handling**

Use `try/catch` for operations that can throw—database calls, external API requests, file I/O:

```php
try {
    $response = wp_remote_get( $api_url );

    if ( is_wp_error( $response ) ) {
        throw new RuntimeException( $response->get_error_message() );
    }

    $body = wp_remote_retrieve_body( $response );
} catch ( RuntimeException $e ) {
    error_log( 'BCM API fetch failed: ' . $e->getMessage() );
    // show a user-friendly message, not the raw exception
    return new WP_Error( 'api_error', __( 'Could not load data. Please try again.', 'bcm-textdomain' ) );
}
```

Always return a `WP_Error` object (not `false` or `null`) so callers can distinguish errors from valid empty results:

```php
// Avoid:
function bcm_get_user_data( $user_id ) {
    if ( ! $user_id ) return false;
    ...
}

// Prefer:
function bcm_get_user_data( $user_id ) {
    if ( ! $user_id ) {
        return new WP_Error( 'missing_id', __( 'A user ID is required.', 'bcm-textdomain' ) );
    }
    ...
}
```

Check return values at the call site:

```php
$data = bcm_get_user_data( $user_id );
if ( is_wp_error( $data ) ) {
    // handle the error
}
```

#### **JavaScript Error Handling**

Wrap async operations in `try/catch` and always handle the rejection path:

```javascript
// Avoid:
const data = await fetch('/wp-json/bcm/v1/items').then(r => r.json());

// Prefer:
try {
  const response = await fetch('/wp-json/bcm/v1/items');
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  const data = await response.json();
} catch (error) {
  console.error('BCM items fetch error:', error);
  showUserFriendlyError();
}
```

Attach a global handler to catch unhandled promise rejections during development:

```javascript
window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled promise rejection:', event.reason);
});
```

#### **Logging Standards**

- Use `error_log()` for PHP errors—these go to the server log, not the browser.
- Always prefix log messages with a team namespace so they're easy to grep: `BCM: ...`
- Log the *context* (what operation failed, relevant IDs), not just the exception message.
- **Never log sensitive data**: passwords, tokens, PII, or full request payloads.

```php
// Too vague:
error_log( 'Something went wrong.' );

// Useful:
error_log( sprintf( 'BCM: Failed to sync user #%d to CRM. Reason: %s', $user_id, $e->getMessage() ) );
```

- In JavaScript, use `console.error()` for errors and `console.warn()` for degraded-but-recoverable states. Strip or gate `console.log` calls behind a debug flag before shipping to production.

#### **User-Facing Error Messages**

Never expose raw exception messages or stack traces to the browser. Show a generic, actionable message to the user and log the details server-side:

```php
// What the user sees:
return new WP_Error( 'sync_failed', __( 'Your data could not be saved. Please try again or contact support.', 'bcm-textdomain' ) );

// What goes in the log:
error_log( 'BCM: CRM sync exception for user #' . $user_id . ': ' . $e->getMessage() );
```

**Remember**: Silent failures are worse than noisy ones. If something breaks, make sure it breaks loudly in the logs and gracefully for the user.

---

### **References**

- [10up Engineering Best Practices](https://10up.github.io/Engineering-Best-Practices/)
- [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/)
- [WordPress VIP Coding Standards](https://github.com/Automattic/VIP-Coding-Standards)
- [WordPress Security Codex](https://developer.wordpress.org/apis/security/)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

---

This guide is your loyal sidekick. It’s here to make your work easier, your code cleaner, and our team happier. So test everything, avoid jQuery like it’s an ex, and don’t forget—checkboxes in PR templates are sacred. Always keep this guide in mind. Happy coding!
