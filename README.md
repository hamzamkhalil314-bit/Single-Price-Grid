# Frontend Mentor - Single Price Grid Component Solution

This is my solution to the Single Price Grid Component challenge on Frontend Mentor. This project helped me practice the fundamentals of HTML and CSS by recreating a design from scratch.

## 📸 Screenshot

## 🔗 Links

- Solution URL: (add your GitHub repo link here)
- Live Site URL: (add your GitHub Pages link here)

## 🛠️ Built With

- Semantic HTML5
- CSS3
- CSS Grid
- Flexbox
- CSS Custom Properties (variables)
- Google Fonts (Karla)

## 📚 What I Learned

While building this project, I learned:

- How to build a two-column layout using CSS Grid with `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr))`, which lets the columns wrap automatically without writing a media query.
- The difference between `justify-items`/`align-items` on a grid container and how `center` shrinks items to their content size instead of letting them stretch to fill the column.
- How `overflow: hidden` on a parent card keeps `border-radius` corners clean even when child sections have their own background colors.
- How to store and reuse design tokens (colors) with CSS custom properties (`:root` variables).
- The difference between `padding` and `margin`, and why `box-sizing: border-box` makes width/height calculations predictable.
- How to combine Flexbox (inside each panel) with Grid (for the overall layout) in the same component.

Example snippet I'm proud of, from the pricing panel:

```css
.card .bottom {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```

## 🚀 Future Improvements

As I continue learning, I plan to:

- Add a proper media query breakpoint instead of relying only on `auto-fit`/`minmax`.
- Improve color contrast and hover/focus states on the Sign Up button for accessibility.
- Organize CSS with a consistent naming convention (e.g. BEM).
- Add a favicon and proper meta tags.
- Build more Frontend Mentor challenges.

## 👨‍💻 Author

- GitHub - [@your-github-username](https://github.com/your-github-username)
- Frontend Mentor - [@your-frontendmentor-username](https://www.frontendmentor.io/profile/your-frontendmentor-username)

## 🙏 Acknowledgements

Thanks to Frontend Mentor for providing real-world frontend challenges to practice HTML and CSS.
