# pagenation-problem-fix-and-seo-optimize

Markdown
# 🚀 Next.js Smart Pagination (URL-Driven + useTransition)

![Next.js](https://img.shields.io/badge/Next.js-14+-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-18+-blue?style=for-the-badge&logo=react)
![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css)
![Author](https://img.shields.io/badge/Author-Sawon-orange?style=for-the-badge)

একটি আধুনিক এবং প্রফেশনাল পেজিনেশন সিস্টেম যা **URL-Driven Architecture** এবং React-এর **`useTransition`** হুক ব্যবহার করে তৈরি। এটি আপনার অ্যাপের ইউজার এক্সপেরিয়েন্সকে করবে আরও স্মুথ এবং এসইও (SEO) ফ্রেন্ডলি।

---

## 📌 কেন এই প্রোজেক্ট? (The Problem)

সাধারণত আমরা `useState` দিয়ে পেজিনেশন করি, যা নিচের সমস্যাগুলো তৈরি করে:
- 🔄 **Refresh Reset:** পেজ রিফ্রেশ দিলে ইউজার আবার ১ নম্বর পেজে ফিরে যায়।
- 📉 **SEO Negative:** সার্চ ইঞ্জিন আলাদা আলাদা পেজ ইনডেক্স করতে পারে না।
- 🔙 **Broken Back Button:** ব্রাউজারের ব্যাক বাটন টিপলে পেজ পরিবর্তন হয় না।
- ⚡ **UI Lag:** বড় ডেটা লোড হওয়ার সময় ইন্টারফেস মাঝে মাঝে "ফ্রিজ" হয়ে থাকে।

---

## 🛠️ সমাধান (The Modern Solution)

এই কম্পোনেন্টটি **URL Query Parameters**-কে 'Single Source of Truth' হিসেবে ব্যবহার করে এবং `useTransition` এর মাধ্যমে UI থ্রেডকে ব্লক না করেই পেজ চেঞ্জ করে।

### ✅ The Professional Way (Optimized Code)

```javascript
'use client'
import { useRouter, useSearchParams } from 'next/navigation';
import { useTransition } from 'react';
import { HiOutlineArrowLeft, HiOutlineArrowRight } from 'react-icons/hi';

/**
 * @author Sawon
 * @description URL-Driven Pagination with Smooth Transitions
 */

const PaginationButton = ({ pageNumber }) => {
    const router = useRouter();
    const searchParams = useSearchParams();
    const [isPending, startTransition] = useTransition();

    const currentPage = Number(searchParams.get('page')) || 1;

    const gotoPage = (page) => {
        const params = new URLSearchParams(searchParams);
        params.set('page', page.toString());
        params.set('limit', '9');

        startTransition(() => {
            router.push(`/all-task?${params.toString()}`, { scroll: false });
        });
    }

    return (
        <div className={`max-w-4xl py-10 mx-auto transition-opacity duration-300 ${isPending ? 'opacity-50' : 'opacity-100'}`}>
            <div className='flex justify-between items-center bg-white p-4 rounded-xl shadow-sm border border-gray-100'>
                
                {/* Previous Button */}
                <div className="w-32">
                    {currentPage > 1 && (
                        <button 
                            disabled={isPending}
                            onClick={() => gotoPage(currentPage - 1)}
                            className='group flex items-center gap-2 px-4 py-2 text-sm font-medium bg-gray-900 text-white border border-gray-300 rounded-lg hover:bg-orange-400 transition-all duration-200 shadow-sm active:scale-95 disabled:cursor-not-allowed'
                        >
                            <HiOutlineArrowLeft className="w-4 h-4 transition-transform group-hover:-translate-x-1" />
                            <span>Previous</span>
                        </button>
                    )}
                </div>

                {/* Page Numbers */}
                <div className='hidden md:flex items-center gap-2'>
                    {[...Array(pageNumber)].map((_, index) => {
                        const page = index + 1;
                        return (
                            <button 
                                key={page} 
                                disabled={isPending}
                                onClick={() => gotoPage(page)}
                                className={`px-4 py-2 text-sm font-medium border rounded-lg transition-all duration-200 ${
                                    page === currentPage 
                                    ? 'bg-gradient-to-r from-emerald-400 to-teal-400 text-white border-transparent shadow-md' 
                                    : 'text-gray-700 bg-white border-gray-300 hover:bg-gray-100'
                                }`}
                            >
                                {page}
                            </button>
                        );
                    })}
                </div>

                {/* Next Button */}
                <div className="w-32 flex justify-end">
                    {currentPage < Number(pageNumber) && (
                        <button 
                            disabled={isPending}
                            onClick={() => gotoPage(currentPage + 1)} 
                            className='group flex items-center gap-2 px-4 py-2 text-sm font-medium bg-gray-900 text-white border border-gray-300 rounded-lg hover:bg-orange-400 transition-all duration-200 shadow-sm active:scale-95 disabled:cursor-not-allowed'
                        >
                            <span>Next</span>
                            <HiOutlineArrowRight className="w-4 h-4 transition-transform group-hover:translate-x-1" />
                        </button>
                    )}
                </div>
            </div>
        </div>
    );
}

export default PaginationButton;
📈 Flowchart: State vs URL Sync
Plaintext
+------------------+         +-------------------+
|   useState Page  |         |  URL-driven Page  |
+------------------+         +-------------------+
        |                          |
        v                          v
   User clicks button         User clicks button
        |                          |
        v                          v
 currentPage state updates   URL query param updates
        |                          |
        v                          v
  Router push fired          Router push fired
        |                          |
        v                          v
Page renders (sometimes wrong)  Page renders correct
        |                          |
        ❌ Random jumps            ✅ Correct & SEO-friendly
💎 Key Benefits
Always URL sync → Refresh-safe.

SEO-friendly → Unique URLs for every page.

Boundary-safe → Automatically handles first and last page logic.

Smooth UX → Using useTransition to prevent UI blocking.

🤝 অবদান রাখুন
আপনার যদি কোনো উন্নত আইডিয়া থাকে, নির্দ্বিধায় Pull Request পাঠান অথবা Issue ক্রিয়েট করুন।

Developed with ❤️ by Sawon 🚀
