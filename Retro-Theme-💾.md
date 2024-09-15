This is the theme being used on [abcdan.fy](https://abcdan.fyi)

```css
/* General Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body and Container */
body {
    font-family: "Courier New", Courier, monospace;
    color: #000;
    background-color: #c0c0c0;
    line-height: 1.4;
    font-size: 16px;
    margin: 0;
    padding: 0;
}

.container {
    width: 800px;
    margin: 20px auto;
    padding: 10px;
    background-color: #fff;
    border: 2px solid #000;
    box-shadow: 5px 5px 0 #000;
}

/* Header */
.header {
    text-align: center;
    margin-bottom: 20px;
    background-color: #008080;
    color: #fff;
    padding: 10px;
    border-bottom: 2px solid #000;
}

.site-title {
    font-size: 36px;
    font-weight: bold;
    margin-bottom: 5px;
}

.site-description {
    font-size: 14px;
}

/* Navigation (if needed) */
.nav {
    text-align: center;
    margin-bottom: 20px;
}

.nav a {
    color: #0000ff;
    margin: 0 5px;
    font-size: 14px;
    text-decoration: none;
}

.nav a:hover {
    text-decoration: underline;
}

/* Blog Article List */
.article-list {
    list-style: none;
    padding: 0;
}

.article-item {
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 1px dashed #000;
}

.article-title {
    font-size: 24px;
    font-weight: bold;
    margin-bottom: 5px;
}

.article-title a {
    color: #000;
    text-decoration: none;
}

.article-title a:hover {
    text-decoration: underline;
}

.article-description {
    font-size: 14px;
    margin-bottom: 5px;
}

.article-date {
    font-size: 12px;
    color: #555;
}

.article-thumbnail {
    max-width: 100%;
    height: auto;
    margin-top: 10px;
    border: 1px solid #000;
}

/* Individual Article Page */
.article-content {
    margin-bottom: 20px;
}

.article-heading {
    font-size: 28px;
    font-weight: bold;
    margin-bottom: 10px;
}

.article-content p {
    font-size: 16px;
    margin-bottom: 10px;
}

.article-content h2,
.article-content h3,
.article-content h4 {
    margin-top: 20px;
    margin-bottom: 10px;
    font-weight: bold;
}

.article-content ul,
.article-content ol {
    margin-left: 20px;
    margin-bottom: 10px;
}

.article-content blockquote {
    margin: 20px 0;
    padding: 10px;
    background-color: #e0e0e0;
    border-left: 4px solid #000;
    font-style: italic;
}

.article-content pre {
    background-color: #e0e0e0;
    padding: 10px;
    overflow-x: auto;
    border: 1px solid #000;
}

.article-content code {
    background-color: #e0e0e0;
    padding: 2px 4px;
    border: 1px solid #000;
}

/* Footer */
.footer {
    text-align: center;
    padding: 10px 0;
    border-top: 2px solid #000;
    background-color: #008080;
    color: #fff;
    font-size: 12px;
    margin-top: 20px;
}

/* Responsive Design */
@media (max-width: 768px) {
    .container {
        width: 100%;
        padding: 10px;
    }

    .site-title {
        font-size: 28px;
    }

    .article-title {
        font-size: 20px;
    }

    .article-heading {
        font-size: 24px;
    }
}
```