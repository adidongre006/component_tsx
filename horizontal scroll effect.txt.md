## horizontal scroll  effect

----------------------------------------------
reference:
no external modules required 

---- only build in functions 
---- difficult to handle data.ts file for images 




--------------------------------

## HorizontalScroll.tsx

"use client";
import { useEffect, useRef } from "react";
import styles from "./Scroll.module.css";


// import { companies, testimonials } from "@/data";
import { scrollItems } from "./types";
export default function HorizontalScroll() {
  const innerRef = useRef<HTMLUListElement>(null);
  useEffect(() => {
    const el = innerRef.current;
    if (!el) return;
    const prefersReducedMotion = window.matchMedia(
      "(prefers-reduced-motion: reduce)",
    ).matches;
    if (prefersReducedMotion) return;
    const children = Array.from(el.children);
    children.forEach((child) => {
      const clone = child.cloneNode(true);
      el.appendChild(clone);
    });

  }, []);

  return (
    <div className={styles.container}>
      <ul ref={innerRef} className={styles.inner}>
        {scrollItems.map((item) => (
          <li key={item.id} className={styles.item}>
            <img src={item.img} alt={item.label} className="md:w-10 w-5" />
            <span className="text-xl ml-1 font-bold leading-[1.6] text-white mt-3.2">
              {item.label}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
}

----------------------------------------------------------------------------------


## css file (Scroll.module.css)

.container {
  display: flex;
  will-change: transform ;
  scroll-behavior: smooth;
  overflow-x: auto;

  max-width: 1400px;
  overflow: hidden;
  mask: linear-gradient(
    90deg,
    transparent,
    white 20%,
    white 80%,
    transparent
  );
  -webkit-mask: linear-gradient(
    90deg,
    transparent,
    white 20%,
    white 80%,
    transparent
  );

}
.inner {
  display: flex;
  gap: 1rem;
  width: max-content;
  animation: scroll 25s linear infinite;
}
.item {
  min-width: 200px;
  padding: 1rem;
  /* background: #3700ffb0; */
  background: #430388;
  border-radius: 0.5rem;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: 600;
}

@keyframes scroll {
  to {
    transform: translateX(calc(-50% - 0.1rem));
  }
}









-----------------------------------------------------------------

## data file (index.ts )




export type ScrollItem = {
  id: string;
  label: string;
  img: string;
  nameImg: string;
};
// Data (JSON-style)
export const scrollItems: ScrollItem[] = [
  { id: "1", label: "React", img: "/re.svg", nameImg: "/hostName.svg" },
  {
    id: "2",
    label: "Next.js",
    img: "/next.svg",
    nameImg: "/cloudName.svg",
  },
  { id: "3", label: "TypeScript", img: "/ts.svg", nameImg: "/appName.svg" },
  { id: "4", label: "Tailwind", img: "/tail.svg", nameImg: "/streamName.svg" },
  { id: "5", label: "Clerk", img: "/c.svg", nameImg: "/dockerName.svg" },
  { id: "6", label: "React", img: "/re.svg", nameImg: "/hostName.svg" },
   { id: "7", label: "TypeScript", img: "/ts.svg", nameImg: "/appName.svg" },
  // { id: "6", label: "Node.js" ,img:"",nameImg:"",},
  // { id: "7", label: "MongoDB" ,img:"",nameImg:"",},
];
