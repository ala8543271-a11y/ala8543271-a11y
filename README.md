```typescript
interface Developer {
  build(idea: Idea): Production
}

interface SecurityMinded {
  harden(app: App): App
  review(target: Scope): Report
}

class Me implements Developer, SecurityMinded {
  readonly speaks = ["Arabic", "English"]

  get whoami(): { now: string[]; stack: string[] } {
    return {
      now: ["full-stack developer", "building Arabic-first web apps"],
      stack: ["my own house standard: secure-by-default Laravel + Vue"],
    }
  }

  get coding(): Record<"expert" | "advanced" | "focus", string[]> {
    return {
      expert: ["Laravel", "Vue", "Tailwind"],
      advanced: ["PHP", "JavaScript", "Node", "MySQL", "Pinia", "Vite"],
      focus: ["application security", "RTL/Arabic UX", "clean architecture"],
    }
  }

  // كل مشروع يُبنى على معيار ثابت: أمان وفحوص CI جاهزة من أول سطر
  build(idea: Idea): Production {
    return this.scaffold(idea).harden(idea.app).ship()
  }

  review(target: Scope): Report {
    if (!target.authorized) throw new Error("consent first, always")
    return this.recon(target).test().fix({ documented: true })
  }

  get contact(): Record<string, string> {
    return {
      github: "ala8543271-a11y",
      // email: "", // أضف بريدك إن أردت
    }
  }
}

export default new Me()
```

<!--
تعديلات مقترحة لك:
- غيّر name على ملفك: Settings → Public profile → Name.
- أضف bio قصير: "full-stack • secure-by-default Laravel + Vue".
- ثبّت (Pin) المستودعات المهمة من صفحتك: Customize your pins.
-->
