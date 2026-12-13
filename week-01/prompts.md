
# SharafAI - Session 1
## Prompt Engineering Assignments

**Course:** SharafAI AI Track  
**Session:** Week 01

---

# Part 1: Lab Exercises

## Exercise 3: UI/UX Specifications

### 1. Weak Prompt
Design a sign-up screen.

### 2. Weak Response
It's a 390×844 phone screen with a warm off-white background and a deep green accent. It has a “Create your account” headline, name, email and password fields with a hint, a primary “Create account” button, Google and Apple options, and a log-in link with terms at the bottom. I assumed a generic app with no brand, so the colors and copy are placeholders. I also tightened the spacing after my layout check showed the first version would run past the bottom edge.
### Screenshot
<img src="weak-prompt-ui.png" alt="Weak Prompt Result" width="200">

### 3. Improved Prompt (T-C-R-E-I)
T — Task
Act as a professional UI/UX designer and product specification writer.
Create a detailed and structured UI specification for a mobile sign-up screen.

C — Context
The screen belongs to a mobile learning application designed for university students.
The application uses Arabic as its primary language, follows a Right-to-Left (RTL) layout, and includes English technical terms where appropriate.
The target users are university students who need a simple, clear, and accessible registration experience.

R — References and Requirements
The sign-up screen must include the following four input fields:
Full Name
University Email
Password
Major
Include the following requirements in the specification:
Components: Identify all UI components, including input fields, labels, buttons, and navigation elements.
Field Validations: Define validation rules for each input field.
Error Messages: Provide clear and helpful error messages in Arabic for invalid or missing inputs.
Screen States: Describe Empty, Loading, and Error states, including how the interface behaves in each state.
Accessibility Notes: Include accessibility recommendations such as readable text, sufficient contrast, clear labels, and screen reader support.
RTL Layout Rules: Explain how the interface should be arranged for Arabic users, including text alignment, input direction, icons, and button placement.
Do not omit any of the four required input fields. If a validation rule or university-specific detail is not provided, clearly identify it as a recommendation or configurable assumption rather than inventing a fixed requirement.

E — Evaluate
Before presenting the final result, evaluate the specification against all the requirements above.
Check that:
All four input fields are included.
Each field has appropriate validation rules.
Arabic error messages are provided.
Empty, Loading, and Error states are covered.
Accessibility requirements are addressed.
RTL layout rules are clearly explained.
Identify any missing or incomplete requirements.

I — Iterate
Revise and improve the specification to address any missing or incomplete requirements.
Ensure that the final result is complete, consistent, practical, and ready for implementation by a development team.

Output Format
Present the final UI specification as a well-organized Markdown table.
Use the following columns:
| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
Write user-facing labels and error messages in Arabic, while keeping technical terms in English.

### 4. Improved Response

# Mobile Sign-Up Screen – UI/UX Specification

**Application Type:** Mobile Learning Application  
**Target Users:** University Students  
**Primary Language:** Arabic  
**Layout Direction:** Right-to-Left (RTL)  
**Platform:** Mobile (iOS and Android)

## 1. UI Components and Functional Specifications

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Header | Page Title | Display the title "إنشاء حساب جديد" at the top of the screen, using a clear and readable font. | Must be visible when the screen loads. | — |
| Header | Subtitle | Display a short description: "أنشئ حسابك وابدأ رحلتك التعليمية معنا." | Provides context and encourages users to register. | — |
| Navigation | Back Button | Display a back arrow in the top-right corner, following the RTL layout. | Navigates to the previous screen when pressed. | — |
| Input Field | Full Name Label | Display the label "الاسم الكامل" above the input field. | Must be clearly associated with the input field. | — |
| Input Field | Full Name Input | Provide a text input field with the placeholder "أدخل اسمك الكامل". | Required field. Accept Arabic and English letters and spaces. Reject numbers and unsupported special characters. Minimum and maximum length should be configurable; recommended minimum is 3 characters. | "يرجى إدخال الاسم الكامل." / "يرجى إدخال اسم صحيح." |
| Input Field | University Email Label | Display the label "البريد الإلكتروني الجامعي" above the input field. | Must clearly identify the required university email. | — |
| Input Field | University Email Input | Provide an email input field with the placeholder "أدخل بريدك الإلكتروني الجامعي". | Required field. Validate email format using standard email validation. University email domain must be configurable according to the institution's policy. | "يرجى إدخال البريد الإلكتروني الجامعي." / "يرجى إدخال بريد إلكتروني صحيح." / "يرجى استخدام البريد الإلكتروني الجامعي المعتمد." |
| Input Field | Password Label | Display the label "كلمة المرور" above the input field. | Must be clearly associated with the password input. | — |
| Input Field | Password Input | Provide a secure password field with the placeholder "أدخل كلمة المرور". Include a Show/Hide Password icon. | Required field. Recommended minimum length is 8 characters. Additional complexity rules, if required, should be configurable according to the application's security policy. | "يرجى إدخال كلمة المرور." / "يجب ألا تقل كلمة المرور عن 8 أحرف." |
| Input Field | Major Label | Display the label "التخصص الجامعي" above the input field. | Must clearly identify the student's academic major. | — |
| Input Field | Major Selection | Provide a searchable dropdown with the placeholder "اختر تخصصك الجامعي". Display available majors in Arabic where possible. | Required field. The student must select a valid major from the available list. The list should be configurable by the university. | "يرجى اختيار التخصص الجامعي." / "التخصص المحدد غير متاح." |
| Input Interaction | Input Focus | Highlight the currently selected input field with a visible border or focus indicator. | Only one field should appear focused at a time. | — |
| Input Interaction | Input Icons | Use appropriate icons where helpful, such as an email icon, password visibility icon, and dropdown arrow. | Icons must not replace text labels. Their direction and placement must respect RTL rules. | — |
| Validation | Required Fields | All four fields must be completed before successful registration. | Validate missing fields when the user submits the form. Display errors next to the relevant fields. | "يرجى تعبئة جميع الحقول المطلوبة." |
| Validation | Real-Time Validation | Validate input while typing or when the user leaves a field (onBlur). | Avoid displaying errors before the user has interacted with a field. | Display the corresponding field-specific error message. |
| Primary Action | Sign-Up Button | Display a prominent button labeled "إنشاء حساب" at the bottom of the form. | When pressed, validate all fields and submit valid information to the registration service. | "يرجى تصحيح الأخطاء قبل المتابعة." |
| Secondary Action | Login Link | Display the text "لديك حساب بالفعل؟ تسجيل الدخول" below the primary button. | Navigate to the Login screen when pressed. | — |
| Feedback | Success Message | Display a success message after successful account creation. | Navigate to the next appropriate screen, such as email verification, if required by the application's authentication flow. | — |

## 2. Screen States

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Empty State | Initial Screen | Display all four empty input fields with their labels and placeholders. The Sign-Up button should be visible. | No errors should appear when the screen first opens. Submitting an empty form should trigger validation. | "يرجى تعبئة جميع الحقول المطلوبة." |
| Loading State | Loading Indicator | Display a loading spinner inside the Sign-Up button or next to it. | Appears when registration data is being submitted. Prevent repeated submissions and temporarily disable the button. | — |
| Loading State | Input Fields | Keep the entered information visible while the request is processing. | Prevent unintended changes during submission, where appropriate. | — |
| Error State | Field Validation Error | Highlight invalid fields using an error border and display the relevant message below each field. | The user can correct the input and resubmit the form. | Display the corresponding Arabic validation message. |
| Error State | Network Error | Display a clear message if the registration request fails because of a network connection problem. | Preserve all entered information and allow the user to retry. | "تعذر الاتصال بالإنترنت. يرجى التحقق من الاتصال والمحاولة مرة أخرى." |
| Error State | Server Error | Display a general error message if the server cannot process the registration request. | Keep the user's entered information and provide a retry option. | "حدث خطأ أثناء إنشاء الحساب. يرجى المحاولة مرة أخرى لاحقاً." |
| Error State | Email Already Registered | Inform the user if the email address is already associated with an existing account. | Allow the user to return to the email field or navigate to Login. | "هذا البريد الإلكتروني مسجل مسبقاً. يمكنك تسجيل الدخول بدلاً من ذلك." |

## 3. Accessibility Requirements

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Accessibility | Typography | Use readable Arabic fonts and appropriate font sizes. Recommended minimum body text size is 16sp. | Ensure text remains readable on different screen sizes. | — |
| Accessibility | Color Contrast | Maintain sufficient contrast between text, backgrounds, input borders, and buttons. Follow WCAG 2.2 AA contrast recommendations. | Normal text should have a contrast ratio of at least 4.5:1. | — |
| Accessibility | Input Labels | Provide a persistent visible label for every input field. Do not rely only on placeholders. | Screen readers should identify each field using its accessible label. | — |
| Accessibility | Screen Reader Support | Provide meaningful accessibility labels and descriptions for buttons, input fields, and interactive icons. | Support VoiceOver on iOS and TalkBack on Android. | — |
| Accessibility | Error Identification | Display validation errors using both text and visual indicators, not color alone. | Associate each error message with its corresponding input field using accessible descriptions. | Use clear Arabic error messages. |
| Accessibility | Touch Targets | Ensure buttons, icons, and interactive elements have sufficiently large touch areas. | Recommended minimum touch target is 44 × 44 pt on iOS and 48 × 48 dp on Android. | — |
| Accessibility | Keyboard Navigation | Support logical navigation between fields and interactive elements. | The keyboard's Next action should move to the next field, and Done should dismiss the keyboard or submit where appropriate. | — |
| Accessibility | Password Visibility | Provide an accessible Show/Hide Password control. | Screen readers should announce the control's current state. | — |

## 4. RTL Layout Rules

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| RTL Layout | Screen Direction | Use Right-to-Left (RTL) as the default layout direction for the entire screen. | Components should follow Arabic reading and navigation order. | — |
| RTL Layout | Text Alignment | Align Arabic titles, labels, descriptions, and error messages to the right. | Maintain consistent alignment throughout the screen. | — |
| RTL Layout | Input Fields | Position labels and input text according to the field's content direction. Arabic text should be RTL, while email addresses and passwords should use LTR input direction. | Prevent incorrect cursor positioning and text rendering. | — |
| RTL Layout | Navigation Icons | Position the back button in the top-right corner and ensure its arrow points in the appropriate navigation direction. | Use direction-aware icons rather than simply mirroring every icon. | — |
| RTL Layout | Input Icons | Place decorative or leading icons consistently according to RTL conventions. Keep password visibility and dropdown controls easy to locate. | Icons must not overlap input text or interfere with text entry. | — |
| RTL Layout | Buttons | Make the primary Sign-Up button full-width or visually prominent, with its label centered. | Maintain consistent positioning and spacing. | — |
| RTL Layout | Form Order | Arrange fields vertically in this order: Full Name, University Email, Password, Major. | Preserve a logical top-to-bottom registration flow. | — |
| RTL Layout | Mixed-Language Content | Ensure English technical content, email addresses, and passwords are displayed correctly inside the Arabic interface. | Use appropriate text direction for mixed Arabic and English content to avoid visual ordering issues. | — |
| RTL Layout | Spacing and Margins | Maintain consistent padding and spacing between fields, labels, and buttons. | Recommended horizontal screen padding is 16–24 dp. | — |

## 5. Final Evaluation Checklist

The specification was reviewed against all the requested requirements and improved to ensure implementation completeness.

| Evaluation Requirement | Expected Result | Final Status |
|---|---|---|
| Full Name field | Included with validation rules and Arabic error messages. | Complete |
| University Email field | Included with email format validation and configurable university domain. | Complete |
| Password field | Included with minimum length recommendation and visibility control. | Complete |
| Major field | Included with searchable dropdown and configurable university majors. | Complete |
| UI Components | Labels, inputs, buttons, icons, and navigation elements are specified. | Complete |
| Field Validations | Each required field has appropriate validation rules. | Complete |
| Arabic Error Messages | Clear Arabic messages are provided for missing and invalid inputs. | Complete |
| Empty State | Initial screen behavior and empty form validation are described. | Complete |
| Loading State | Loading indicator, disabled submission, and input behavior are specified. | Complete |
| Error State | Field, network, server, and duplicate email errors are covered. | Complete |
| Accessibility | Typography, contrast, screen readers, touch targets, and keyboard navigation are addressed. | Complete |
| RTL Layout | Text alignment, input direction, icons, buttons, and form order are explained. | Complete |
| Configurable Assumptions | University email domains, available majors, and password complexity policies are identified as configurable. | Complete |

**Final Assessment:** The specification covers all requested requirements and is ready to serve as an implementation reference for the UI/UX design and mobile development teams.

**Implementation Note:** The university's approved email domains, available academic majors, and final password security policy must be confirmed before development. The recommended values in this document should not be treated as fixed university requirements.

### Screenshot 
<img src="improved-prompt-ui.png" alt="Improved Prompt Result" width="200">

### 5. Evaluation and Iteration
بعد الحصول على نتيجة البرومبت المحسّن، قمت بمراجعة المخرجات والتأكد من أنها تغطي المتطلبات التي حددتها في البرومبت.

لاحظت أن النتيجة كانت أكثر تفصيلاً وتنظيماً من النتيجة السابقة، حيث تم تقسيم مواصفات واجهة التسجيل إلى عدة جداول تشمل عناصر الواجهة، وقواعد التحقق من الحقول، ورسائل الخطأ، وحالات الشاشة، ومتطلبات إمكانية الوصول، وقواعد تصميم RTL.

كما تمت مراجعة قائمة التقييم النهائية (Final Evaluation Checklist)، والتي ساعدت على التأكد من وجود جميع العناصر المطلوبة وعدم إغفال أي منها.

خلال العمل واجهت مشكلة في تنسيق الجداول عند نسخها إلى GitHub، حيث ظهرت بعض المعلومات كنص متواصل بدلاً من جداول منظمة. لذلك طلبت من الذكاء الاصطناعي إعادة تنسيق الإجابة باستخدام صيغة Markdown الصحيحة، وبعد ذلك أصبحت الجداول تظهر بشكل صحيح.

وفي النهاية، احتفظت أيضاً بصورة التصميم المرئي الناتج عن البرومبت المحسّن لإظهار شكل واجهة التسجيل المقترحة.

### 6. Comparison and Analysis
من خلال التجربتين، لاحظت وجود فرق واضح بين النتيجة التي حصلت عليها باستخدام البرومبت الضعيف والنتيجة التي حصلت عليها باستخدام البرومبت المحسّن.

في التجربة الأولى، استخدمت أمراً بسيطاً جداً وهو "Design a sign-up screen"، وكانت النتيجة عبارة عن تصميم مرئي لواجهة تسجيل حساب مع وصف مختصر لبعض عناصرها. لكن النتيجة لم تتضمن جميع التفاصيل المطلوبة، مثل قواعد التحقق من الحقول، ورسائل الخطأ، وحالات الشاشة، ومتطلبات إمكانية الوصول، وقواعد تصميم RTL.

أما في التجربة الثانية، فقد استخدمت إطار T-C-R-E-I لكتابة برومبت أكثر وضوحاً وتفصيلاً، حيث حددت دور الذكاء الاصطناعي، وسياق التطبيق، والمتطلبات المطلوبة، بالإضافة إلى طلب مراجعة النتيجة وتحسينها.

نتيجة لذلك، حصلت على مواصفات أكثر شمولاً وتنظيماً، وتم عرض المعلومات ضمن جداول Markdown، مع تغطية العناصر المطلوبة وإضافة قائمة تقييم نهائية للتأكد من اكتمال المواصفات.

من خلال هذه المقارنة، استنتجت أن جودة إجابة الذكاء الاصطناعي تعتمد بشكل كبير على طريقة صياغة البرومبت ووضوح التعليمات المقدمة له. فكلما كانت المهمة والمتطلبات أكثر تحديداً، كانت النتيجة أقرب إلى الهدف المطلوب وأكثر فائدة في العمل.

------

## Exercise 4: Algorithm Efficiency - Two Sum

### 1. Weak Prompt
سرع هالكود

### 2. Weak Response
  ```python
def two_sum(nums: list[int], target: int) -> list[int] | None:
    seen: dict[int, int] = {}

    for idx, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], idx]
        seen[num] = idx

    return None


print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

### 3. Improved Prompt (T-C-R-E-I)
T — Task
Act as a professional Python developer and algorithm optimization expert.
Improve the given Two Sum Python code by optimizing its time complexity from O(N²) to O(N).

C — Context
The code solves the Two Sum problem, where the goal is to find two different indices in a list of integers such that the values at those indices add up to a given target.
The solution should be efficient, easy to understand, and compatible with Python.

R — References and Requirements
Use a Python dictionary (dict) as a Hash Map to store previously visited numbers and their indices.
Solve the problem using a single pass through the list.
Do not use nested loops.
Handle the following edge cases:
Empty input list.
No valid solution.
Negative numbers.
Duplicate numbers.
Using the same number twice is allowed only if it appears at two different indices.
Do not use external libraries.

E — Evaluate
Make sure that:
The time complexity is O(N).
The space complexity is O(N).
The solution correctly handles all the edge cases.
The code is readable and easy to understand.

I — Iterate
If the solution does not meet all the requirements, review it and improve it until it satisfies them.
Expected Output:
The complete optimized Python code.
A table comparing the time and space complexity before and after optimization.
At least five test cases using assert statements to verify the solution, including the edge cases.
Here is the original code:
 ```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

### 4. Improved Response
```python
from typing import List, Optional

def two_sum(nums: List[int], target: int) -> Optional[List[int]]:
    """Return two distinct indices whose values sum to target in O(N) time."""
    seen: dict[int, int] = {}

    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i

    return None

if __name__ == "__main__":
    # Standard case
    assert two_sum([2, 7, 11, 15], 9) == [0, 1]

    # Empty input list
    assert two_sum([], 9) is None

    # No valid solution
    assert two_sum([1, 2, 3], 10) is None

    # Negative numbers
    assert two_sum([-3, 4, 3, 90], 0) == [0, 2]
    assert two_sum([-10, -2, -5, 1], -7) == [1, 2]

    # Duplicate numbers (valid pair at two distinct indices)
    assert two_sum([3, 3], 6) == [0, 1]
    assert two_sum([4, 2, 4, 7], 8) == [0, 2]

    # Same value appears once (cannot use the same index twice)
    assert two_sum([3, 2, 4], 6) == [1, 2]

    print("All assertions passed.")
```

Metric | Before Optimization (Nested Loops) | After Optimization (Single-Pass Hash Map) | Notes |
---|---|---|---|
Time Complexity | O(N²) | O(N) | Each element is visited once; average dictionary lookup and insert are O(1). |
Space Complexity | O(1) | O(N) | Up to N elements may be stored in `seen` before finding a match or exhausting the list. |

### Edge Cases Covered
* **Empty list (`[]`):** `enumerate([])` runs zero iterations and returns `None` safely.
* **No valid solution:** Completes the scan without finding `target - num` in `seen` and returns `None`.
* **Negative numbers:** Subtraction (`target - num`) and dictionary keys work identically with negative integers and zero.
* **Duplicate numbers:** Checking `complement in seen` before `seen[num] = i` matches an earlier occurrence at a smaller index (`[0, 1]` for `[3, 3]`, target `6`). If `[3, 2, 4]` has target `6`, index `0` (`3`) is stored in `seen`, `6 - 3 = 3` is not matched against itself, and `[1, 2]` is returned.
  
### 5. Evaluation and Iteration


قدّم الأمر المحسّن نتيجة جيدة ومتكاملة، حيث استخدم الكود قاموس Dictionary لتحسين أداء الخوارزمية، واستبدل الحلقتين المتداخلتين بحلقة واحدة، مما خفّض التعقيد الزمني من O(N²) إلى O(N).

كما تضمّن الرد جدولاً لمقارنة التعقيد واختبارات assert للتحقق من الحالات الخاصة، مثل القائمة الفارغة والأرقام السالبة والأرقام المكررة وعدم وجود حل.

كانت النتيجة مطابقة للمتطلبات، ولم تكن هناك حاجة إلى تعديلات أساسية.

### 6. Comparison and Analysis
كان الأمر الضعيف عاماً وغير محدد، لذلك لم يوضّح بشكل كافٍ طريقة التحسين أو النتيجة المطلوبة.

أما الأمر المحسّن، فقد حدّد المطلوب بوضوح باستخدام إطار T-C-R-E-I، ووضّح طريقة التحسين والحالات الخاصة وشكل الإجابة المتوقعة.
| وجه المقارنة | الأمر الضعيف | الأمر المحسّن |
| --- | --- | --- |
| التعليمات | عامة | واضحة ومفصلة |
| هدف التحسين | غير محدد | الوصول إلى O(N) |
| طريقة الحل | غير محددة | استخدام Dictionary |
| الحالات الخاصة | غير مذكورة | محددة بوضوح |
| شكل الإجابة | غير محدد | كود وجدول واختبارات |

----------------------------------------------------------------------------------------------------

# Part 2: Weekly Assignment
## 1. شرح المشكلة (Problem Description)

لدينا ملف نصي كبير يحتوي على حوالي 1,000,000 رابط URL. تتمثل المهمة في تطوير برنامج باستخدام Python لمعالجة هذه الروابط واستخراج أسماء النطاقات (Domains) الفريدة منها.

يجب على البرنامج حساب عدد مرات ظهور كل نطاق في الملف، ثم عرض النتائج مرتبة ترتيباً تنازلياً، بدءاً من النطاق الأكثر تكراراً وصولاً إلى الأقل تكراراً.

ينبغي أن يكون الحل بأعلى كفاءة ممكنة من حيث الوقت واستهلاك الذاكرة. ونظراً إلى الحجم الكبير للملف، يجب معالجة البيانات سطراً بسطر (Line by Line) بدلاً من تحميل الملف كاملاً إلى الذاكرة.

كما يجب أن يكون البرنامج قادراً على التعامل مع أشكال مختلفة من الروابط، بما في ذلك روابط `http` و`https`، ووجود البادئتين `www.` و`m.`، مع الاحتفاظ بالنطاقات الفرعية الأخرى (Subdomains)، بالإضافة إلى تجاهل الروابط غير الصالحة والأسطر الفارغة.

## 2. البرومبت (Prompt)

أنت مبرمج Python محترف ومتخصص في تحسين أداء الخوارزميات ومعالجة البيانات الكبيرة.

أريد منك كتابة برنامج Python يقوم باستخراج أسماء النطاقات (Domains) من ملف نصي يحتوي على حوالي 1,000,000 رابط URL، ثم حساب عدد مرات ظهور كل نطاق وترتيب النتائج من الأكثر تكراراً إلى الأقل.

### المتطلبات:

1. اقرأ الملف سطراً بسطر (Line by Line)، ولا تحمّل الملف كاملاً إلى الذاكرة.
2. استخدم مكتبة `urllib.parse` لتحليل الروابط واستخراج أسماء النطاقات.
3. استخدم `collections.Counter` لحساب تكرار النطاقات.
4. وحّد أسماء النطاقات بإزالة البادئتين `www.` و`m.` فقط، مع الاحتفاظ بالنطاقات الفرعية الأخرى مثل `docs.python.org`.
5. تعامل مع اختلاف بروتوكولات الروابط مثل `http` و`https`، وكذلك الروابط التي لا تحتوي على بروتوكول.
6. تجاهل الأسطر الفارغة والروابط غير الصالحة دون إيقاف البرنامج.
7. رتّب النتائج تنازلياً حسب عدد مرات التكرار.
8. اجعل الحل فعالاً من حيث الوقت والذاكرة.

### المطلوب في الإجابة:

- تقديم كود Python كامل وقابل للتنفيذ.
- شرح مختصر لطريقة عمل الكود.
- توضيح التعقيد الزمني (Time Complexity) والتعقيد المكاني (Space Complexity).
- توضيح كيفية تشغيل البرنامج باستخدام اسم ملف الروابط كمدخل.
- التأكد من أن الكود يتعامل مع الحالات الخاصة المذكورة أعلاه.

## 3. الكود الناتج (Generated Code)

تم توليد الكود التالي باستخدام الذكاء الاصطناعي، ثم مراجعته وتصحيح تنسيقه للتأكد من قابليته للتنفيذ وتوافقه مع متطلبات المهمة.

```python
from __future__ import annotations

import argparse
from collections import Counter
from pathlib import Path
from urllib.parse import urlparse


def normalize_domain(raw_url: str) -> str | None:
    """
    Extracts and normalizes the domain from a URL.
    Removes www. and m. prefixes only.
    Returns None for empty or invalid URLs.
    """

    url = raw_url.strip()

    if not url:
        return None

    # Add a default scheme if the URL has no scheme.
    if url.startswith("//"):
        url = f"http:{url}"
    elif "://" not in url:
        url = f"http://{url}"

    try:
        parsed = urlparse(url)

        # Accept only HTTP and HTTPS URLs.
        if parsed.scheme not in {"http", "https"}:
            return None

        host = parsed.hostname

        if not host:
            return None

        # Validate the port if one is present.
        _ = parsed.port

    except ValueError:
        return None

    domain = host.lower().rstrip(".")

    # Remove www. and m. prefixes while preserving other subdomains.
    while domain.startswith(("www.", "m.")):
        domain = domain.split(".", 1)[1]

    # Basic validation of domain labels.
    labels = domain.split(".")

    if len(labels) < 2:
        return None

    for label in labels:
        if (
            not label
            or len(label) > 63
            or label.startswith("-")
            or label.endswith("-")
            or not all(char.isalnum() or char == "-" for char in label)
        ):
            return None

    return domain


def count_domains(file_path: Path) -> Counter[str]:
    """Read the file line by line and count domain occurrences."""

    counts: Counter[str] = Counter()

    with file_path.open(
        "r",
        encoding="utf-8",
        errors="replace"
    ) as file:

        for line in file:
            domain = normalize_domain(line)

            if domain is not None:
                counts[domain] += 1

    return counts


def main() -> None:
    parser = argparse.ArgumentParser(
        description="Extract domains from a URL file and sort them by frequency."
    )

    parser.add_argument(
        "input_file",
        type=Path,
        help="Path to the text file containing URLs."
    )

    parser.add_argument(
        "-n",
        "--top",
        type=int,
        default=None,
        help="Number of most frequent domains to display."
    )

    args = parser.parse_args()

    if not args.input_file.is_file():
        parser.error(f"File not found: {args.input_file}")

    if args.top is not None and args.top <= 0:
        parser.error("--top must be a positive number.")

    counts = count_domains(args.input_file)

    # Sort domains by frequency in descending order.
    ranked = counts.most_common(args.top)

    for domain, frequency in ranked:
        print(f"{domain}: {frequency}")


if __name__ == "__main__":
    main()
```

## 4. شرح طريقة عمل الكود (Code Explanation)

يتكون البرنامج من مجموعة من الدوال، ولكل دالة وظيفة محددة:

**1. استيراد المكتبات (Libraries):**

- `argparse`: لاستقبال اسم الملف والخيارات من سطر الأوامر.
- `Counter`: لحساب عدد مرات تكرار كل نطاق.
- `Path`: للتعامل مع مسارات الملفات والتحقق من وجودها.
- `urlparse`: لتحليل روابط URL واستخراج اسم المضيف (Hostname).

**2. دالة normalize_domain():**

تستقبل رابط URL وتقوم بالخطوات التالية:

- إزالة المسافات الزائدة والتحقق من أن السطر غير فارغ.
- إضافة بروتوكول افتراضي `http://` عند عدم وجود بروتوكول.
- تحليل الرابط باستخدام `urlparse`.
- استخراج اسم المضيف باستخدام `parsed.hostname`.
- تحويل اسم النطاق إلى أحرف صغيرة باستخدام `lower()`.
- إزالة البادئتين `www.` و`m.` مع الاحتفاظ ببقية النطاقات الفرعية.
- التحقق بشكل أولي من صحة تنسيق النطاق.
- إعادة اسم النطاق الصحيح، أو `None` إذا كان الرابط غير صالح.

**3. دالة count_domains():**

تقوم بفتح الملف وقراءته سطراً بسطر باستخدام حلقة `for`، ثم تستدعي دالة `normalize_domain()` لمعالجة كل رابط.

إذا تم استخراج نطاق صالح، يتم تحديث عدّاده باستخدام `Counter`.

**4. الدالة main():**

تمثل نقطة البداية الرئيسية للبرنامج، وتقوم باستقبال اسم الملف من المستخدم، والتحقق من وجوده، ثم استدعاء دالة حساب التكرارات.

بعد ذلك تستخدم `most_common()` لترتيب النطاقات تنازلياً حسب عدد مرات ظهورها، وتطبع النتائج.

## 5. التعقيد الزمني والمكاني (Time and Space Complexity)

**أولاً: التعقيد الزمني (Time Complexity)**

يمكن تحليل أداء البرنامج من خلال مرحلتين:

- **قراءة البيانات ومعالجتها:** يتم المرور على كل سطر مرة واحدة، واستخراج النطاق وتحديث `Counter` بمتوسط زمن \(O(1)\) لكل عملية تحديث. لذلك تبلغ كلفة هذه المرحلة تقريباً \(O(N)\)، بافتراض أن طول الرابط محدود.
- **ترتيب النتائج:** تستخدم الدالة `most_common()` لترتيب النطاقات حسب التكرار، وتبلغ كلفة الترتيب الكامل \(O(U \log U)\).

حيث:

- \(N\): عدد الروابط الموجودة في الملف.
- \(U\): عدد النطاقات الفريدة بعد توحيدها.

إذن التعقيد الزمني الإجمالي هو:

\[
O(N + U \log U)
\]

**ثانياً: التعقيد المكاني (Space Complexity)**

لا يتم تحميل جميع الروابط إلى الذاكرة، بل تتم قراءتها سطراً بسطر.

يتم تخزين النطاقات الفريدة وعدد مرات ظهورها فقط داخل `Counter`، لذلك يعتمد استهلاك الذاكرة على عدد النطاقات الفريدة وليس على العدد الإجمالي للروابط.

إذن التعقيد المكاني هو:

\[
O(U)
\]

حيث \(U\) هو عدد النطاقات الفريدة.

وهذا يجعل الحل مناسباً لمعالجة الملفات الكبيرة، لأنه لا يحتاج إلى تخزين مليون رابط في الذاكرة دفعة واحدة.


## 6. اختبار الكود (Testing)
بعد الانتهاء من كتابة الكود، قمت باختباره باستخدام ملف العينة `battle_urls_sample.txt` المرفق مع الوظيفة، وذلك للتأكد من صحة استخراج النطاقات وحساب عدد مرات تكرارها.

### أمر تشغيل البرنامج (Execution Command)
تم تشغيل البرنامج من خلال Terminal باستخدام الأمر التالي:

```bash
python solution.py battle_urls_sample.txt
```
يقوم هذا الأمر بتشغيل ملف `solution.py` وتمرير ملف الروابط `battle_urls_sample.txt` إليه كمدخل، ليبدأ البرنامج بمعالجة الروابط واستخراج النطاقات وحساب تكرارها.

### نتائج الاختبار (Test Results)
بعد تنفيذ الأمر السابق، ظهرت النتائج التالية:

```text
kaggle.com: 6
stackoverflow.com: 5
wikipedia.org: 5
sharafai.example: 5
huggingface.co: 4
youtube.com: 4
arxiv.org: 4
medium.com: 3
github.com: 2
docs.python.org: 2
```
تم حفظ النتائج أيضاً في ملف `results.txt` للاحتفاظ بمخرجات الاختبار.

### ملاحظات على النتائج
- تم استخراج 10 نطاقات فريدة من ملف العينة.
- تم حساب عدد مرات ظهور كل نطاق بشكل صحيح.
- ظهرت النتائج مرتبة تنازلياً حسب عدد مرات التكرار.
- تم توحيد النطاقات التي تحتوي على البادئتين `www.` و`m.`.
- تم الاحتفاظ بالنطاقات الفرعية الأخرى مثل `docs.python.org`.

وبناءً على الاختبار، عمل البرنامج بنجاح على ملف العينة وأنتج النتائج المتوقعة.

## 7. تقييم الحل (Solution Evaluation)
بعد اختبار البرنامج باستخدام ملف العينة، تم تقييم الحل وفق المعايير التالية:
### 1. صحة الكود (Code Correctness)
عمل البرنامج بنجاح، واستخرج 10 نطاقات فريدة، وحسب عدد مرات تكرارها دون أخطاء.

### 2. الكفاءة (Efficiency)
يعتمد البرنامج على قراءة الملف سطراً بسطر، مما يقلل استهلاك الذاكرة. التعقيد الزمني للمعالجة هو تقريباً \(O(N)\)، مع تكلفة إضافية لترتيب النتائج، والتعقيد المكاني هو \(O(U)\).

### 3. الحالات الخاصة (Edge Cases)
يتعامل البرنامج مع `http` و`https`، ويزيل `www.` و`m.`، ويحافظ على النطاقات الفرعية الأخرى، كما يتجاهل الأسطر الفارغة وبعض الروابط غير الصالحة.

### 4. جودة الأمر (Prompt Quality)
كان البرومبت واضحاً ومنظماً، وحدد المهمة والمتطلبات التقنية وشروط الكفاءة والتعامل مع الحالات الخاصة.

----------------------------------------------------------------------------------------------------
# Part 3: Weekly Assignment

## Five Improved Prompts Using T-C-R-E-I

| No. | Prompt 1: Server Log Analysis (تحليل سجلات الخادم) |
|---|---|
| **Weak Prompt (البرومبت الضعيف)** | `Analyze this server log file and find errors.` |
| **Weak Response Summary (ملخص الرد الضعيف)** | قام الذكاء الاصطناعي بتحليل ملف السجلات وحدد أخطاء وتحذيرات في أربع خدمات: `payment-api` و`db-pool` و`auth-service` و`catalog-api`.<br><br>• **Payment API:** تكرار أخطاء انتهاء المهلة أثناء الاتصال ببوابة البنك.<br>• **Database Connection Pool:** تكرار أخطاء تجاوز الحد الأقصى للاتصالات.<br>• **Authentication Service:** ظهور توقيع JWT غير صالح ومحاولات فاشلة لإدخال كلمة المرور.<br>• **Catalog API:** ظهور خطأ `NullPointerException` في `ProductMapper`.<br><br>اقترح الرد أسباباً محتملة وخطوات للتحقق من هذه المشكلات. لكنه ذكر في ملخصه الأولي وجود 6 أخطاء بدلاً من العدد الصحيح وهو 8 أخطاء، رغم أن جدوله التفصيلي أدرج الأخطاء الثمانية بشكل صحيح. |
| **Improved Prompt (T-C-R-E-I) (البرومبت المحسّن)** | **T - Task:** تصرّف كمهندس برمجيات خلفي (Backend Engineer) محترف ومتخصص في تحليل سجلات الأنظمة، وقم بتحليل ملف سجلات الخادم بدقة وإنشاء تقرير منظم وواضح.<br><br>**C - Context:** يحتوي الملف على سجلات من عدة خدمات، منها خدمات المصادقة والدفع وقاعدة البيانات والكتالوج.<br><br>**R - Requirements:**<br>• تحديد عدد السجلات من كل مستوى: `ERROR` و`WARN` و`INFO` و`CRITICAL` إن وجدت.<br>• تحليل جميع الأخطاء وتصنيفها حسب نوع الخطأ والخدمة المتأثرة.<br>• توضيح وصف كل خطأ وعدد مرات حدوثه والتوقيت الدقيق والخدمة المتأثرة والمعرّفات المرتبطة به عند توفرها.<br>• تقديم تفسيرات محتملة تستند فقط إلى المعلومات الموجودة في السجلات.<br>• تحديد الأخطاء المتكررة والأخطاء التي ظهرت مرة واحدة فقط.<br>• تحليل العلاقات المحتملة بين الأحداث، مثل مشكلات اتصالات قاعدة البيانات والاستعلامات البطيئة، مع التمييز بين الحقائق والتفسيرات المحتملة.<br>• تقديم خطوات محددة لاستكشاف أسباب كل نوع من الأخطاء.<br>• مراجعة جميع أسطر الملف والتحقق من صحة الأعداد واكتمال التحليل، والتأكد من أن مجموع الأخطاء المصنفة يساوي العدد الإجمالي لأخطاء `ERROR`، وعدم اختراع معلومات غير موجودة.<br><br>**E - Evaluate:** مراجعة النتائج للتأكد من دقتها واكتمالها، والتحقق من عدم الخلط بين مستويات السجلات المختلفة.<br><br>**I - Iterate:** تحسين التحليل من خلال اكتشاف أي معلومات ناقصة وإضافة التفاصيل اللازمة، مع تصحيح أي أخطاء في الأعداد أو التصنيف.<br><br>**Output Format:** تقديم النتائج ضمن الأقسام التالية: `Log Summary & Error Overview` و`Error Breakdown Table` و`Notable Patterns: Repeated vs. Unusual Errors` و`Troubleshooting Steps` و`Verification & Review Check`.<br><br>يجب أن تكون الدقة أهم من الافتراضات، وألا يتم ذكر أي عدد غير صحيح أو اعتبار التحذيرات والمعلومات أخطاءً. |
| **Improved Response Summary (ملخص الرد المحسّن)** | قام الذكاء الاصطناعي بتحليل جميع الأسطر الخمسة عشر في الملف، وحدد بشكل صحيح 8 أخطاء موزعة على 4 أنواع مختلفة وفي 4 خدمات.<br><br>• **Payment API:** ثلاثة أخطاء انتهاء مهلة أثناء الاتصال ببوابة البنك.<br>• **Database Connection Pool:** ثلاثة أخطاء تجاوز الحد الأقصى للاتصالات.<br>• **Authentication Service:** خطأ واحد متعلق بتوقيع JWT غير صالح.<br>• **Catalog API:** خطأ واحد من نوع `NullPointerException` في `ProductMapper` عند السطر 88.<br><br>كما ميّز بين الأخطاء المتكررة والأخطاء الفردية، وقدم خطوات لاستكشاف أسبابها، وتحقق من صحة الأعداد النهائية: 8 أخطاء `ERROR` و3 تحذيرات `WARN` و4 رسائل `INFO`، دون وجود أي رسائل `CRITICAL`. |
| **Evaluation and Iteration (التقييم والتحسين)** | أظهر الرد المحسّن تحسناً واضحاً مقارنة بالرد الضعيف. فقد عالج مشكلة عدم دقة عدد الأخطاء، وأضاف تعليمات واضحة لتصنيف الأخطاء وتحديد توقيتها وعدد مرات تكرارها، مع مراجعة جميع أسطر الملف والتحقق من صحة النتائج.<br><br>بعد تطبيق البرومبت المحسّن، أصبح التحليل أكثر دقة وشمولية، وتم تحديد جميع الأخطاء والأعداد بشكل صحيح. |
| **Why Is It Better? (لماذا البرومبت المحسّن أفضل؟)** | لأنه لا يكتفي بطلب عام لتحليل السجلات، بل يحدد دور الذكاء الاصطناعي والسياق والمتطلبات وطريقة تقييم النتائج وتحسينها. كما يحدد شكل المخرجات المطلوبة ويطلب التحقق من صحة الأعداد وعدم اختراع معلومات غير موجودة. وهذا يجعل النتائج أكثر دقة وتنظيماً وسهولة في المراجعة. |

| No. | Prompt 2: Login System Testing (Gemini vs Claude) |
|---|---|
| **Weak Prompt (البرومبت الضعيف)** | `Write test cases for a login system.` |
| **Weak Response – Claude (ملخص رد كلود)** | قدّم Claude مجموعة من حالات اختبار تسجيل الدخول، وقسّمها إلى أربع فئات: الاختبارات الوظيفية، والتحقق من المدخلات والحدود، والأمان، والجلسات وسهولة الاستخدام. تضمنت الحالات تسجيل الدخول الصحيح والخاطئ، والحقول الفارغة، والبريد الإلكتروني غير الصحيح، وSQL Injection، وXSS، وقفل الحساب، وانتهاء الجلسة. تميز الرد بتنوع الحالات وتنظيمها وتحديد خطوات التنفيذ والنتائج المتوقعة. لكنه افترض بعض خصائص النظام، مثل قفل الحساب بعد خمس محاولات وخيار Remember Me، دون أن تكون محددة في البرومبت. |
| **Weak Response – Gemini (ملخص رد جيميناي)** | قدّم Gemini 15 حالة اختبار موزعة على ثلاث فئات: الاختبارات الوظيفية والتحقق من المدخلات، وحالة الحساب والجلسات، والأمان والحالات الاستثنائية. شملت الحالات تسجيل الدخول الصحيح والخاطئ، والحسابات غير المفعّلة، والحقول الفارغة، والحماية من محاولات الدخول المتكررة، وSQL Injection وXSS. تميز الرد بتقديم المتطلبات السابقة وخطوات التنفيذ والنتائج المتوقعة، لكنه احتوى على مشكلات في تنسيق الجداول، كما أن حالة الاختبار الأخيرة لم تكن مكتملة، وبعض السيناريوهات جُمعت ضمن حالة واحدة. |
| **Improved Prompt (T-C-R-E-I) (البرومبت المحسّن)** | **T - Task:** Act as a professional Software Tester and create comprehensive test cases for a user login system.<br><br>**C - Context:** The system allows registered users to log in using an email address and password.<br><br>**R - Requirements:**<br>• Include valid login credentials.<br>• Test incorrect email addresses and passwords.<br>• Test empty input fields.<br>• Test invalid email formats.<br>• Include boundary and negative test cases.<br>• Specify the expected result for each test case.<br><br>**E - Evaluate:** Review the test cases to ensure they cover normal, invalid, and unexpected user inputs without unnecessary duplication.<br><br>**I - Iterate:** Improve the test cases by identifying missing scenarios and adding any necessary tests.<br><br>**Output Format:** Present the test cases in a Markdown table with the following columns: Test Case ID, Description, Input, Expected Result, and Test Type. |
| **Improved Response – Claude (ملخص رد كلود المحسّن)** | قدّم Claude 43 حالة اختبار موزعة بين حالات الاختبار الأساسية والحالات المضافة بعد التقييم والتحسين. شملت الاختبارات تسجيل الدخول الصحيح والخاطئ، والتحقق من البريد الإلكتروني، والحقول الفارغة، وحدود طول المدخلات، واختبارات الأمان والجلسات. تميز الرد بالتنظيم الواضح وتحديد المدخلات والنتائج المتوقعة ونوع كل اختبار. كما أضاف مرحلة تقييم حدد فيها السيناريوهات الناقصة، ثم أضاف حالات جديدة لمعالجتها، مثل SQL Injection وXSS وقفل الحساب وانتهاء الجلسة. ومع ذلك، افترض بعض الإعدادات غير المحددة في البرومبت، مثل مدة قفل الحساب وانتهاء الجلسة. |
| **Improved Response – Gemini (ملخص رد جيميناي المحسّن)** | قدّم Gemini 23 حالة اختبار شملت تسجيل الدخول الصحيح والخاطئ، والتحقق من المدخلات والبريد الإلكتروني، والحقول الفارغة، والحدود الدنيا والعليا للمدخلات، واختبارات الأمان مثل SQL Injection وXSS وقفل الحساب. تميز الرد بتنوع السيناريوهات وتوضيح المدخلات والنتائج المتوقعة لكل حالة. لكنه لم يعرض النتائج ضمن جدول Markdown منظم بشكل صحيح، ولم يتضمن مرحلة مستقلة للتقييم والتحسين، كما احتوت بعض الحالات على تفاصيل غير مكتملة أو تحتاج إلى توضيح. |
| **Evaluation and Iteration (التقييم والتحسين)** | أظهر البرومبت المحسّن تحسناً في جودة النتائج مقارنة بالبرومبت الضعيف؛ فقد أصبحت حالات الاختبار أكثر تفصيلاً، وشملت أنواعاً مختلفة من المدخلات والسيناريوهات.<br><br>بالنسبة إلى Claude، ساعدت التعليمات على تنظيم حالات الاختبار وتحديد المدخلات والنتائج المتوقعة، كما قام النموذج بتقييم الحالات الأساسية وإضافة سيناريوهات ناقصة، ليصل العدد إلى 43 حالة اختبار.<br><br>أما Gemini، فقد قدّم 23 حالة اختبار متنوعة، لكنه لم يلتزم بشكل جيد بتنسيق جدول Markdown المطلوب، ولم يعرض مرحلة مستقلة للتقييم والتحسين.<br><br>يمكن تحسين النتائج أكثر من خلال تحديد متطلبات نظام تسجيل الدخول الفعلية، وتجنب افتراض سياسات غير مذكورة، والتأكيد على الالتزام بتنسيق الجدول وإكمال جميع حالات الاختبار. |
| **Why Is It Better? (لماذا البرومبت المحسّن أفضل؟)** | لأن البرومبت المحسّن يحدد دور الذكاء الاصطناعي وسياق النظام ومتطلبات الاختبار بشكل واضح، بدلاً من الاكتفاء بطلب عام لكتابة حالات اختبار. كما يطلب تغطية حالات تسجيل الدخول الصحيحة والخاطئة، والتحقق من المدخلات، والحالات الحدية والسلبية، وتحديد النتيجة المتوقعة لكل اختبار. ويضيف مرحلتي التقييم والتحسين لاكتشاف السيناريوهات الناقصة، مما يساعد على إنتاج حالات اختبار أكثر شمولية وتنظيماً. |
| **Model Comparison (المقارنة بين Gemini وClaude)** | **Claude:** قدّم 43 حالة اختبار، وتميز بالتنظيم الواضح وتنوع السيناريوهات وإضافة مرحلة تقييم وتحسين. لكنه افترض بعض إعدادات النظام غير المحددة في البرومبت.<br><br>**Gemini:** قدّم 23 حالة اختبار، وغطّى عدداً جيداً من السيناريوهات الوظيفية والأمنية والحدية، لكنه كان أضعف من ناحية تنسيق الجدول واكتمال بعض التفاصيل، ولم يقدم مرحلة مستقلة للتقييم والتحسين.<br><br>**النتيجة:** في هذه التجربة، كان أداء Claude أفضل من حيث شمولية حالات الاختبار وتنظيمها وتطبيق فكرة التقييم والتحسين، بينما قدم Gemini نتائج جيدة لكنها احتاجت إلى تحسين في التنسيق والاكتمال. ولا يعني العدد الأكبر وحده أن جميع حالات الاختبار أكثر دقة. |

| No. | Prompt 3: Machine Learning |
|---|---|
| **Weak Prompt (البرومبت الضعيف)** | `Explain Machine Learning.` |
| **Weak Response - Summary (ملخص الرد الضعيف)** | قدّم الذكاء الاصطناعي شرحاً عاماً لمفهوم Machine Learning باعتباره فرعاً من الذكاء الاصطناعي يساعد الحواسيب على تعلّم الأنماط من البيانات بدلاً من الاعتماد فقط على التعليمات المحددة مسبقاً. وشرح أربعة أنواع من التعلّم، وهي Supervised Learning وUnsupervised Learning وSelf-Supervised Learning وReinforcement Learning. كما تناول مراحل العمل في تعلّم الآلة، مثل جمع البيانات وتجهيزها وتدريب النموذج وتقييمه ونشره ومراقبته، وتطرّق إلى مفاهيم مثل Overfitting وUnderfitting وGeneralization. |
| **Improved Prompt (البرومبت المحسّن)** | **T - Task:** Act as an AI instructor and explain Machine Learning to a beginner. <br><br> **C - Context:** The explanation is intended for a university student who is learning Artificial Intelligence and has limited previous knowledge of Machine Learning. <br><br> **R - Requirements:** <br> - Define Machine Learning in simple and clear language. <br> - Explain the difference between traditional programming and Machine Learning. <br> - Describe the main types of Machine Learning: Supervised Learning, Unsupervised Learning, and Reinforcement Learning. <br> - Give practical examples for each type. <br> - Explain important technical terms such as Dataset, Feature, Label, Model, Training, Testing, Overfitting, and Generalization. <br> - Describe the basic stages of building a Machine Learning model. <br><br> **E - Evaluate:** Check that the explanation is accurate, logically organized, beginner-friendly, and includes all the requested topics without unnecessary complexity. <br><br> **I - Iterate:** Improve the explanation by identifying missing concepts, simplifying difficult terms, and adding examples where needed. <br><br> **Output Format:** Use clear headings, bullet points, and comparison tables where appropriate. |
| **Improved Response - Summary (ملخص الرد المحسّن)** | قدّم الذكاء الاصطناعي شرحاً أكثر تنظيماً لمفهوم Machine Learning، ووضّح الفرق بين البرمجة التقليدية وتعلّم الآلة. ثم شرح الأنواع الرئيسية الثلاثة: Supervised Learning وUnsupervised Learning وReinforcement Learning، مع تقديم أمثلة عملية لكل نوع. كما أضاف جدول مقارنة بينها، وشرح مجموعة من المصطلحات الأساسية مثل Dataset وFeature وLabel وModel وTraining and Testing Data وOverfitting وGeneralization وLoss Function. وفي النهاية، وضّح المراحل الأساسية لبناء نموذج تعلّم الآلة، بدءاً من تجهيز البيانات وصولاً إلى التدريب والتقييم. |
| **Evaluation and Iteration (التقييم والتطوير)** | كان الرد الأول مفيداً في تقديم معلومات عامة عن تعلّم الآلة، لكنه احتوى على عدة مصطلحات تقنية ولم يقدّم تبسيطاً كافياً لها. بعد تحسين البرومبت، أصبح الرد أكثر تنظيماً وشمولاً، وتضمّن أمثلة عملية وجدول مقارنة وشرحاً للمصطلحات الأساسية. ومع ذلك، بقيت بعض المفاهيم التقنية بحاجة إلى تبسيط إضافي لتكون أسهل على المبتدئين. |
| **Why Is It Better? (لماذا البرومبت المحسّن أفضل؟)** | البرومبت المحسّن أفضل لأنه حدّد المهمة والسياق والمستوى المطلوب للشرح، كما وضّح المواضيع التي يجب تناولها وطريقة تنظيم الإجابة. وهذا ساعد في الحصول على نتيجة أكثر تفصيلاً وترتيباً، بدلاً من الاكتفاء بشرح عام عن تعلّم الآلة. | |

| No. | Prompt 4: Maze Game Level Design |
|---|---|
| **Weak Prompt (البرومبت الضعيف)** | `Give me ideas for maze game levels.` |
| **Weak Response - Summary (ملخص الرد الضعيف)** | قدّم الذكاء الاصطناعي مجموعة من الأفكار الإبداعية لتصميم مراحل متنوعة في لعبة المتاهة، وقسّمها إلى خمسة أقسام رئيسية: أفكار تعتمد على الرؤية والإضاءة مثل المتاهات المظلمة، وبيئات متغيرة مثل البوابات الملونة والغرف الدوّارة، وتغييرات في حركة اللاعب مثل الأرضيات الجليدية والبوابات الناقلة، وتحديات تعتمد على الضغط والمطاردة مثل الحمم المتصاعدة والأعداء المتحركين. كما اقترح تسلسلاً عاماً لخمس مراحل يبدأ بمتاهة بسيطة وينتهي بمرحلة نهائية تجمع عدة تحديات. |
| **Improved Prompt (البرومبت المحسّن)** | **T - Task:** Act as an experienced Godot game designer and help me design creative and engaging levels for a 2D maze game. <br><br> **C - Context:** I am developing a 2D maze game using the Godot Engine. I want to create multiple levels that become progressively more challenging while keeping the gameplay interesting and enjoyable. <br><br> **R - Requirements:** <br> - Suggest 5 different maze levels with gradually increasing difficulty, starting from beginner-friendly and ending with a challenging final level. <br> - Give each level a unique name and a clear objective. <br> - Describe the maze layout and the main obstacles or challenges in each level. <br> - Introduce gameplay elements such as keys, locked doors, moving obstacles, traps, collectibles, or time limits where appropriate. <br> - Explain how each level differs from the previous one. <br> - Make sure the ideas are suitable for a 2D maze game and are realistic to implement using Godot. <br> - Avoid overly complicated mechanics that would require advanced programming skills. <br><br> **E - Evaluate:** Review the proposed levels to ensure that the difficulty progression is balanced, each level introduces an interesting challenge, and the ideas are practical and suitable for a beginner-level Godot project. <br><br> **I - Iterate:** Improve the level designs by identifying repetitive ideas, balancing difficult challenges, and suggesting adjustments that make the gameplay more enjoyable and coherent. <br><br> **Output Format:** Present the results in a Markdown table with the following columns: Level Number, Level Name, Difficulty, Main Objective, Obstacles and Challenges, and Special Mechanics. <br><br> After the table, briefly explain how the five levels create a gradual and engaging gameplay experience. |
| **Improved Response - Summary (ملخص الرد المحسّن)** | قدّم الذكاء الاصطناعي تصميماً متكاملاً لخمس مراحل للعبة متاهة ثنائية الأبعاد، مع تدرّج واضح في مستوى الصعوبة. تضمنت المرحلة الأولى جمع ثلاث قطع ذهبية لفتح بوابة الخروج، والثانية البحث عن مفاتيح لفتح الأبواب، والثالثة تجنب الفخاخ والأعداء المتحركين، والرابعة التنقل في متاهة مظلمة وإضاءة المشاعل، أما الخامسة فجمعت عدة تحديات سابقة مع مؤقت للهروب من المتاهة. كما شرح الاختلاف بين المراحل، وربط آليات اللعب بعناصر Godot مثل `Area2D` و`Timer` و`Path2D` و`PointLight2D`. وفي النهاية، قدّم تقييماً لتدرّج الصعوبة واقتراحات لتحسين تصميم المراحل وتجنب تكرار الأفكار وجعل التحديات أكثر توازناً. |
| **Evaluation and Iteration (التقييم والتطوير)** | كان الرد الأول غنياً بالأفكار الإبداعية، لكنه بقي عاماً ولم يحدد عدداً معيناً من المراحل أو أهدافاً واضحة لكل مرحلة، كما لم يربط الأفكار بشكل مباشر بمحرك Godot. بعد تحسين البرومبت، أصبح الرد أكثر تفصيلاً وتنظيماً، وحدد خمس مراحل بأهداف وعقبات وآليات لعب مختلفة، مع توضيح كيفية زيادة الصعوبة تدريجياً. كما أضاف اقتراحات لتحسين التصميم وتجنب تكرار التحديات. ومع ذلك، بقيت بعض التفاصيل التقنية متقدمة نسبياً للمبتدئين، ولم يتضمن الرد مخططات فعلية لتوزيع الممرات والعقبات داخل المراحل. |
| **Why Is It Better? (لماذا البرومبت المحسّن أفضل؟)** | البرومبت المحسّن أفضل لأنه حدد نوع اللعبة ومحرك التطوير وعدد المراحل ومستوى الصعوبة المطلوب، كما طلب تفاصيل واضحة عن أهداف المراحل والعقبات وآليات اللعب. وساعد تحديد شكل الإجابة المطلوب على الحصول على نتائج أكثر تنظيماً وتفصيلاً، بدلاً من مجرد تقديم أفكار عامة وغير مترابطة. |

| No. | Prompt 5: Understanding SQL JOINs |
|---|---|
| **Weak Prompt** | Explain SQL JOINs. |
| **Weak Response** | قدّم النموذج تعريفاً لمفهوم SQL JOIN، وشرح أنه يُستخدم لدمج السجلات من جدولين أو أكثر بالاعتماد على عمود مشترك، غالباً Primary Key وForeign Key. كما عرض جدول مقارنة بين أنواع JOIN الأساسية، وهي INNER JOIN وLEFT JOIN وRIGHT JOIN وFULL OUTER JOIN وCROSS JOIN، وقدم أمثلة على استعلامات SQL لبعض هذه الأنواع باستخدام جدولي Customers وOrders. بالإضافة إلى ذلك، تناول بعض المفاهيم الإضافية مثل SELF JOIN وANTI-JOIN، وتكرار السجلات، والفرق بين ON وWHERE. كانت الإجابة صحيحة ومفيدة، لكنها لم تتضمن جداول بيانات فعلية أو نتائج متوقعة للاستعلامات أو شرحاً تفصيلياً لكل نتيجة، مما جعلها أقل ملاءمة للمبتدئين. |
| **Improved Prompt (T-C-R-E-I)** | **T – Task:**<br>Act as an experienced Database Instructor and explain SQL JOINs to a beginner student.<br><br>**C – Context:**<br>I am a university student studying Database Systems. I have basic knowledge of SQL tables but I need a clear and practical explanation of how JOINs work and why they are used.<br><br>**R – Requirements:**<br>- Start by explaining what SQL JOIN is and why it is needed.<br>- Explain the difference between Primary Keys and Foreign Keys in the context of joining tables.<br>- Use two small sample tables, such as `Students` and `Courses`, with realistic sample data.<br>- Explain the following JOIN types separately: `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, and `CROSS JOIN`.<br>- For each JOIN type, provide:<br>  - A simple explanation in beginner-friendly language.<br>  - A SQL query example.<br>  - The expected result of the query using the sample tables.<br>  - A short explanation of why certain rows appear or do not appear in the result.<br>- Include a comparison table that clearly summarizes the differences between all JOIN types.<br>- Explain common mistakes beginners make when using JOINs and how to avoid them.<br><br>**E – Evaluate:**<br>Review the explanation to ensure that all JOIN types are explained accurately, the SQL examples are consistent with the sample tables, and the expected results match the queries.<br><br>**I – Iterate:**<br>Improve the explanation by identifying unclear parts, correcting any inconsistencies, and adding examples where necessary to make the topic easier to understand.<br><br>**Output Format:**<br>Organize the explanation using clear headings, numbered sections, SQL code blocks, and Markdown tables. Use simple language suitable for a beginner university student. |
| **Improved Response** | قدّم النموذج شرحاً تعليمياً شاملاً ومنظماً بدأ بتوضيح مفهوم SQL JOIN وعلاقته بتطبيع قواعد البيانات (Normalization)، ثم شرح الفرق بين Primary Key وForeign Key. بعد ذلك، استخدم جدولين تجريبيين هما Students وCourses يحتويان على بيانات فعلية، وشرح أنواع JOIN الخمسة بشكل منفصل. تضمن شرح كل نوع تعريفاً مبسطاً واستعلام SQL كاملاً والنتيجة المتوقعة ضمن جدول، مع تفسير سبب ظهور السجلات أو عدم ظهورها. كما أضاف جدول مقارنة شاملاً بين جميع الأنواع، وقسماً خاصاً بالأخطاء الشائعة وطرق تجنبها، مثل نسيان شرط ON والتعامل مع NULL وغموض أسماء الأعمدة وتكرار السجلات. |
| **Evaluation and Iteration** | أظهرت المقارنة أن البرومبت الضعيف أدى إلى إجابة مختصرة نسبياً ركزت على التعريفات والمقارنة والأمثلة البرمجية، دون تقديم بيانات تجريبية ونتائج متوقعة تساعد على فهم كيفية عمل JOIN عملياً. أما البرومبت المحسّن فقد أدى إلى إجابة أكثر تفصيلاً وتنظيماً، تضمنت جميع أنواع JOIN مع أمثلة ونتائج فعلية وتفسيرات واضحة. كما أن استخدام نفس الجداول في جميع الأمثلة ساعد على ربط المعلومات ببعضها وتسهيل فهمها. **التقييم النهائي:** البرومبت الضعيف مناسب للحصول على نظرة عامة عن الموضوع، بينما البرومبت المحسّن أكثر ملاءمة للتعلم والفهم العملي، ولذلك يُعد الأفضل من حيث وضوح التعليمات وشمولية الإجابة. |
| **Why Is It Better?** | البرومبت المحسّن أفضل لأنه لم يكتفِ بطلب شرح عام لمفهوم SQL JOIN، بل حدد مستوى المتعلم والسياق التعليمي والمعلومات التي يجب تضمينها في الإجابة. كما طلب استخدام جداول تجريبية واستعلامات SQL ونتائج متوقعة لكل نوع من أنواع JOIN، مع تفسير النتائج وتوضيح الأخطاء الشائعة. وساعد استخدام إطار T-C-R-E-I على تنظيم التعليمات وتحديد معايير تقييم الإجابة وتحسينها. ونتيجة لذلك، حصلنا على شرح متكامل يجمع بين الجانب النظري والتطبيق العملي، ويجعل الموضوع أسهل للفهم بالنسبة لطالب جامعي مبتدئ. |
