**BCM Engineering Department Coding Guidelines**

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

### **4. AI-Assisted Development**

AI tools can help engineers move faster, but they do not replace engineering judgment, ownership, or review. Treat AI-assisted work as code you authored yourself.

#### **Appropriate Uses**

- Explore unfamiliar code and summarize existing behavior.
- Draft implementation plans before making code changes.
- Generate boilerplate, tests, documentation, and migration notes.
- Review code for bugs, edge cases, accessibility issues, and security risks.
- Explain errors, logs, stack traces, or unfamiliar APIs.
- Compare implementation options and tradeoffs.

#### **Required Safeguards**

- Review and understand all AI-generated code before committing it.
- Run the relevant tests, builds, linters, and syntax checks before opening a PR.
- Verify that suggested APIs, dependencies, commands, and examples actually exist.
- Keep changes scoped. Do not accept broad rewrites unless the task explicitly calls for one.
- Check generated code for security, performance, accessibility, compatibility, and maintainability issues.
- Do not use AI output as a substitute for peer review.

#### **Data and Privacy**

- Do not paste secrets, credentials, API keys, tokens, private certificates, or production environment values into AI tools.
- Do not share customer data, private user data, unpublished business-sensitive material, or production database dumps with AI tools.
- Redact sensitive logs before asking an AI tool to analyze them.
- Prefer local or repository-scoped AI tooling for codebase-specific work when available.
- If you are unsure whether information is safe to share with an AI tool, ask the engineering team lead first.

#### **Code Ownership and PRs**

- The engineer submitting the PR is responsible for the correctness and quality of AI-assisted code.
- Be ready to explain the implementation, tradeoffs, and failure modes during review.
- Mention AI assistance in the PR notes when it materially shaped the implementation or review.
- Reviewers should apply the same or higher scrutiny to AI-assisted code.
- Remove unexplained generated code, unused dependencies, fake APIs, and placeholder examples before merging.

#### **AI-Assisted Work Checklist**

- Sensitive data has been removed or redacted.
- The generated output has been reviewed manually.
- The implementation matches the codebase's existing patterns.
- Relevant tests, builds, linters, or syntax checks have been run.
- Documentation has been updated where needed.
- The PR author can explain the change without relying on the AI transcript.

---

### **5. WordPress/Gutenberg Blocks**

This section applies to BCM WordPress projects that use custom Gutenberg blocks, especially repositories with a core block and addon block architecture.

#### **Block Placement**

- Put globally available blocks in `includes/blocks`.
- Put addon-specific blocks in `includes/addons/{addon}/blocks`.
- Put scrollytelling blocks in the `animations` addon unless there is a clear reason for the block to be globally available.
- Keep child-only blocks close to their parent block. For example, a carousel slide block should live alongside the carousel block and declare its parent in `block.json`.

#### **Block Metadata**

- Every block must have a `block.json` file.
- Use `block.json` for the block name, title, description, category, icon, keywords, supports, scripts, styles, parent blocks, allowed blocks, and example previews.
- Use stable block names. Do not rename an existing block slug, saved markup structure, or CSS selector contract unless there is a migration or deprecation plan.
- Use the correct category:
  - `bcm-blocks` for standard BCM blocks.
  - `bcm-scrollytelling` for scrollytelling blocks.

#### **Dynamic Rendering**

- Use `render.php` for dynamic blocks that need server-side output.
- Sanitize attributes before using them.
- Escape every output value with the appropriate WordPress escaping function, such as `esc_html()`, `esc_attr()`, or `esc_url()`.
- Use `get_block_wrapper_attributes()` for wrapper attributes where possible.
- If required public data is missing, return an empty string on the frontend instead of rendering broken markup.
- Editor-only fallback notices should only be shown to users with the appropriate editing capability.

#### **Editor and Frontend JavaScript**

- Keep editor behavior in `src/js/index.js` and supporting editor files such as `src/js/edit.js`.
- Keep frontend behavior in `src/js/frontend.js`.
- Use `@wordpress/*` packages for editor code and `@wordpress/i18n` for editor-facing strings.
- Frontend scripts should initialize after DOM readiness and should guard against duplicate initialization when needed.
- Prefer native browser APIs for frontend JavaScript.

#### **Parent and Child Blocks**

- Use `parent` in child block metadata when the block should only be inserted inside a specific parent.
- Use `allowedBlocks` on parent blocks to limit valid children.
- Use `InnerBlocks` in the editor and `InnerBlocks.Content` in `save.js` when saved child content must be available to a dynamic parent render callback.
- Do not expose child-only blocks as standalone user workflows unless the editor experience is intentionally designed for that.

#### **Block Preview Images**

- Add inserter previews for user-facing blocks when a preview asset exists.
- Store preview assets in `src/images/preview.png` or `src/images/preview.gif`.
- Add an `example` entry in `block.json` with `_isPreview: true`.
- Add `_isPreview` as a boolean attribute with a default of `false`.
- In the editor entrypoint, render the imported preview asset when `_isPreview` is true.
- Do not require previews for child-only blocks or blocks without a preview asset.

#### **Build Output**

- Core blocks compile to `build/blocks`.
- Addon blocks compile to `includes/addons/{addon}/build`.
- Run the repository build after changing block source files:
  ```bash
  npm run build
  ```
- Run PHP syntax checks after changing PHP render files:
  ```bash
  php -l path/to/render.php
  ```
- If a known build warning exists, document it in the PR notes and confirm that the command still exits successfully.

#### **Documentation Requirements**

- Update block documentation when adding, moving, or changing a user-facing block.
- Update the central block catalog when the block list changes.
- Add or update addon documentation for addon-owned blocks.
- Document addon requirements, build paths, frontend behavior, editor usage, and known limitations.
- If a block name remains as a legacy implementation detail, explain the user-facing name and compatibility reason in the docs.

#### **Block PR Checklist**

- The block appears in the correct inserter category.
- The block renders in the editor.
- The block renders on the frontend when its parent addon is enabled.
- Dynamic render files pass `php -l`.
- `npm run build` completes successfully.
- Inserter preview images work when preview assets exist.
- Parent and child block insertion flows work as expected.
- Existing saved content remains compatible.
- Related documentation has been updated.

---

### **6. Git Workflow and Version Control**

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

### **7. Testing and Quality Assurance**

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

### **8. Accessibility**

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

### **9. Internationalization (i18n)**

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

### **10. Styling Guidelines**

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

### **References**

- [10up Engineering Best Practices](https://10up.github.io/Engineering-Best-Practices/)
- [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/)
- [WordPress VIP Coding Standards](https://github.com/Automattic/VIP-Coding-Standards)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

---

This guide is your loyal sidekick. It’s here to make your work easier, your code cleaner, and our team happier. So test everything, avoid jQuery like it’s an ex, and don’t forget—checkboxes in PR templates are sacred. Always keep this guide in mind. Happy coding!
