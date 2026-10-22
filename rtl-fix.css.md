/* راست‌چین کردن متن فارسی */
.markdown-source-view,
.markdown-preview-view {
  direction: rtl;
  text-align: right;
}

/* چپ‌چین نگه داشتن فرمول‌ها */
.MathJax,
.math-block {
  direction: ltr !important;
  text-align: center !important;
}

/* کدها و فرمول‌های درون‌خطی */
code, .math {
  direction: ltr !important;
  unicode-bidi: embed;
}