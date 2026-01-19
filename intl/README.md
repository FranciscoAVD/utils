## **File Structure**
```
src/
|--lib/
|  |--intl/
|  |  |--en.json
|  |  |--es.json
|  |  |--get-dictionary.ts
|--proxy.ts // middleware.ts Next v16 < 
```

```typescript
/*
@file get-dictionary.ts
*/
import "server-only";

const dictionaries = {
  en: () => import("./en.json").then((mod) => mod.default),
  es: () => import("./es.json").then((mod) => mod.default),
};

const getDictionary = async (locale: keyof typeof dictionaries) =>
  dictionaries[locale]();
```

```typescript
/*
@file proxy.ts
*/
import { NextResponse, type NextRequest } from "next/server";

const LOCALES = ["en", "es"];
const DEFAULT_LOCALE = "en";
const COOKIE_NAME = "NEXT_LOCALE";

function getPreferredLocale(req: NextRequest): string {
  const acceptLang = req.headers.get("accept-language") as string;

  if (!acceptLang) return DEFAULT_LOCALE;

  const langs = acceptLang
    .split(",")
    .map((entry) => {
      const [lang, weight] = entry.split(";q=");
      return {
        locale: lang.split("-")[0].trim(),
        q: weight ? parseFloat(weight) : 1.0,
      };
    })
    .sort((a, b) => b.q - a.q);

  for (const { locale } of langs) {
    if (LOCALES.includes(locale)) return locale;
  }

  return DEFAULT_LOCALE;
}

export function proxy(req: NextRequest) {
  const cookie = req.cookies.get(COOKIE_NAME)?.value;
  const pathname = req.nextUrl.pathname;
  const toSpanish = pathname.startsWith("/es");

  let targetLocale: string;

  if (cookie && LOCALES.includes(cookie)) {
    targetLocale = cookie;
  } else {
    // Fallback to preferred
    targetLocale = getPreferredLocale(req);
  }

  if (targetLocale === "es" && !toSpanish) {
    const response = NextResponse.redirect(new URL(`/es${pathname}`, req.url));
    if (!cookie)
      response.cookies.set(COOKIE_NAME, "es", {
        path: "/",
        maxAge: 60 * 60 * 24 * 365,
      });
    return response;
  }

  if (targetLocale === "en" && toSpanish) {
    const newPath = pathname.replace(/^\/es/, "") || "/";
    const response = NextResponse.redirect(new URL(newPath, req.url));
    if (!cookie)
      response.cookies.set(COOKIE_NAME, "en", {
        path: "/",
        maxAge: 60 * 60 * 24 * 365,
      });
    return response;
  }

  const response = NextResponse.next();
  if (!cookie) {
    response.cookies.set(COOKIE_NAME, targetLocale, {
      path: "/",
      maxAge: 60 * 60 * 24 * 365,
    });
  }
  return response;
}

export const config = {
  matcher: [
    // Exclude API routes, static files, image optimizations, and .png files
    "/((?!api|_next/static|_next/image|favicon.ico|.*\\.png$).*)",
  ],
};
```
