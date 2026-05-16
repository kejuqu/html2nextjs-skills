# Component Patterns Reference

This document defines the patterns for generating React components from HTML elements.

## Component Decision Matrix

When converting HTML to React, decide the component type using this matrix:

| HTML Pattern | Component Type | Location | shadcn/ui Match |
|-------------|----------------|----------|-----------------|
| `<button>` with variants | UI Primitive | `packages/ui` | `Button` |
| `<input>`, `<textarea>`, `<select>` | UI Primitive | `packages/ui` | `Input`, `Textarea`, `Select` |
| `<table>` with data | UI Primitive | `packages/ui` | `Table` |
| `<dialog>` or modal overlay | UI Primitive | `packages/ui` | `Dialog` |
| `<nav>` with links | App Component | `apps/web/components` | Custom |
| `<header>` / `<footer>` | App Component | `apps/web/components` | Custom |
| Hero section | Page Section | `apps/web/components` | Custom |
| Feature card (repeated 3x) | App Component | `apps/web/components` | `Card` |
| Contact form | Feature Component | `apps/web/components` | `Form` + `Input` |
| Login/Signup form | Feature Component | `apps/web/components` | `Form` + `Input` |
| Dashboard widget | Feature Component | `apps/web/components` | Custom |
| Image gallery | App Component | `apps/web/components` | Custom |
| Slider / Carousel | UI Primitive | `packages/ui` | `Carousel` (if added) |
| Toast notification | UI Primitive | `packages/ui` | `Toaster` + `toast` |

## Component File Templates

### UI Primitive (in packages/ui)

Use for generic, reusable elements that wrap DOM primitives.

```tsx
// packages/ui/src/components/alert.tsx
import * as React from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const alertVariants = cva(
  "relative w-full rounded-lg border px-4 py-3 text-sm",
  {
    variants: {
      variant: {
        default: "bg-background text-foreground",
        destructive:
          "border-destructive/50 text-destructive dark:border-destructive",
      },
    },
    defaultVariants: {
      variant: "default",
    },
  }
);

export interface AlertProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof alertVariants> {}

export function Alert({ className, variant, ...props }: AlertProps) {
  return (
    <div
      role="alert"
      className={cn(alertVariants({ variant }), className)}
      {...props}
    />
  );
}
Alert.displayName = "Alert";

export function AlertTitle({
  className,
  ...props
}: React.HTMLAttributes<HTMLHeadingElement>) {
  return (
    <h5
      className={cn("mb-1 font-medium leading-none tracking-tight", className)}
      {...props}
    />
  );
}
AlertTitle.displayName = "AlertTitle";

export function AlertDescription({
  className,
  ...props
}: React.HTMLAttributes<HTMLParagraphElement>) {
  return (
    <div
      className={cn("text-sm opacity-90", className)}
      {...props}
    />
  );
}
AlertDescription.displayName = "AlertDescription";
```

### App Component (in apps/web)

Use for domain-specific components that are not reusable across projects.

```tsx
// apps/web/components/site-header.tsx
import Link from "next/link";
import { useTranslations } from "next-intl";
import { Button } from "@repo/ui/components/button";
import { useAuthStore } from "@/stores/use-auth-store";

export function SiteHeader() {
  const t = useTranslations("SiteHeader");
  const { user, logout } = useAuthStore();

  return (
    <header className="sticky top-0 z-50 w-full border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60">
      <div className="container flex h-14 items-center">
        <Link href="/" className="mr-6 flex items-center space-x-2">
          <span className="font-bold">{t("brand")}</span>
        </Link>
        <nav className="flex flex-1 items-center space-x-6 text-sm font-medium">
          <Link href="/features">{t("features")}</Link>
          <Link href="/pricing">{t("pricing")}</Link>
        </nav>
        <div className="flex items-center space-x-4">
          {user ? (
            <Button variant="ghost" onClick={logout}>
              {t("logout")}
            </Button>
          ) : (
            <Button asChild>
              <Link href="/login">{t("login")}</Link>
            </Button>
          )}
        </div>
      </div>
    </header>
  );
}
```

### Page Section (in apps/web)

Use for page-specific sections that compose other components.

```tsx
// apps/web/components/hero-section.tsx
import { useTranslations } from "next-intl";
import { Button } from "@repo/ui/components/button";

export function HeroSection() {
  const t = useTranslations("HeroSection");

  return (
    <section className="container flex flex-col items-center gap-6 pb-8 pt-6 md:py-10">
      <h1 className="text-3xl font-extrabold leading-tight tracking-tighter md:text-5xl lg:text-6xl">
        {t("headline")}
      </h1>
      <p className="max-w-[700px] text-lg text-muted-foreground">
        {t("subheadline")}
      </p>
      <div className="flex gap-4">
        <Button size="lg">{t("primaryCta")}</Button>
        <Button variant="outline" size="lg">
          {t("secondaryCta")}
        </Button>
      </div>
    </section>
  );
}
```

### Form Component (in apps/web)

Use for any interactive form. Always pair with react-hook-form and zod.

```tsx
// apps/web/components/contact-form.tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { useTranslations } from "next-intl";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@repo/ui/components/form";
import { Input } from "@repo/ui/components/input";
import { Textarea } from "@repo/ui/components/textarea";
import { Button } from "@repo/ui/components/button";
import { toast } from "@repo/ui/components/toaster";

const contactSchema = z.object({
  name: z.string().min(2, "nameTooShort"),
  email: z.string().email("invalidEmail"),
  message: z.string().min(10, "messageTooShort"),
});

type ContactFormValues = z.infer<typeof contactSchema>;

export function ContactForm() {
  const t = useTranslations("ContactForm");
  const form = useForm<ContactFormValues>({
    resolver: zodResolver(contactSchema),
    defaultValues: { name: "", email: "", message: "" },
  });

  async function onSubmit(values: ContactFormValues) {
    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(values),
      });

      if (!response.ok) throw new Error();

      toast.success(t("success"));
      form.reset();
    } catch {
      toast.error(t("error"));
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>{t("name")}</FormLabel>
              <FormControl>
                <Input placeholder={t("namePlaceholder")} {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>{t("email")}</FormLabel>
              <FormControl>
                <Input type="email" placeholder={t("emailPlaceholder")} {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <FormField
          control={form.control}
          name="message"
          render={({ field }) => (
            <FormItem>
              <FormLabel>{t("message")}</FormLabel>
              <FormControl>
                <Textarea placeholder={t("messagePlaceholder")} {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? t("sending") : t("submit")}
        </Button>
      </form>
    </Form>
  );
}
```

### Async Data Component

Use for components that fetch data in Server Components.

```tsx
// apps/web/components/user-list.tsx
import { getUsers } from "@/lib/api";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@repo/ui/components/table";

export async function UserList() {
  const users = await getUsers();

  return (
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead>Name</TableHead>
          <TableHead>Email</TableHead>
          <TableHead>Role</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        {users.map((user) => (
          <TableRow key={user.id}>
            <TableCell>{user.name}</TableCell>
            <TableCell>{user.email}</TableCell>
            <TableCell>{user.role}</TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

## Component Composition Rules

### Slots Pattern

For complex components with multiple regions, use composition:

```tsx
// Prefer this:
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Description</CardDescription>
  </CardHeader>
  <CardContent>Content</CardContent>
  <CardFooter>Footer</CardFooter>
</Card>

// Over this:
<Card title="Title" description="Description" content="Content" footer="Footer" />
```

### Polymorphic Components

Use `asChild` for polymorphic behavior:

```tsx
<Button asChild>
  <Link href="/dashboard">Dashboard</Link>
</Button>
```

### forwardRef Pattern

Always forward refs for UI primitives:

```tsx
export const Input = React.forwardRef<
  HTMLInputElement,
  React.InputHTMLAttributes<HTMLInputElement>
>(({ className, type, ...props }, ref) => {
  return (
    <input
      type={type}
      className={cn(
        "flex h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-sm shadow-sm transition-colors",
        className
      )}
      ref={ref}
      {...props}
    />
  );
});
Input.displayName = "Input";
```

## HTML to Tailwind v4 Mapping

Common CSS patterns and their Tailwind v4 equivalents:

| CSS Pattern | Tailwind v4 Utility |
|------------|---------------------|
| `display: flex` | `flex` |
| `justify-content: center` | `justify-center` |
| `align-items: center` | `items-center` |
| `gap: 16px` | `gap-4` |
| `padding: 24px` | `p-6` |
| `margin-top: 32px` | `mt-8` |
| `max-width: 1200px` | `max-w-6xl` |
| `border-radius: 8px` | `rounded-lg` |
| `box-shadow: 0 4px 6px rgba(0,0,0,0.1)` | `shadow-md` |
| `position: sticky; top: 0` | `sticky top-0` |
| `z-index: 50` | `z-50` |
| `background-color: white` | `bg-background` |
| `color: #333` | `text-foreground` |
| `font-size: 14px` | `text-sm` |
| `font-weight: 600` | `font-semibold` |
| `opacity: 0.5` | `opacity-50` |
| `pointer-events: none` | `pointer-events-none` |
| `overflow: hidden` | `overflow-hidden` |
| `text-align: center` | `text-center` |
| `text-decoration: underline` | `underline` |
| `cursor: pointer` | `cursor-pointer` |
| `transition: all 0.2s` | `transition-all duration-200` |
| `transform: translateY(-50%)` | `-translate-y-1/2` |

## Responsive Mapping

| Breakpoint | Width | Tailwind Prefix |
|-----------|-------|-----------------|
| Mobile | < 640px | default (no prefix) |
| Tablet | >= 640px | `sm:` |
| Small Desktop | >= 768px | `md:` |
| Desktop | >= 1024px | `lg:` |
| Wide | >= 1280px | `xl:` |
| Ultra-wide | >= 1536px | `2xl:` |

Always design mobile-first: base styles for mobile, then add `md:`, `lg:` overrides.

## Accessibility Requirements

Every generated component must satisfy:

1. **Color contrast**: Minimum 4.5:1 for normal text, 3:1 for large text
2. **Focus states**: Visible focus ring on all interactive elements
3. **ARIA labels**: Icon-only buttons must have `aria-label`
4. **Semantic HTML**: Use `<nav>`, `<main>`, `<section>`, `<article>` appropriately
5. **Form labels**: Every input must have an associated `<label>`
6. **Error announcements**: Form errors must use `aria-live` or `role="alert"`
7. **Keyboard navigation**: All interactive elements must be reachable via Tab
8. **Reduced motion**: Respect `prefers-reduced-motion` for animations
