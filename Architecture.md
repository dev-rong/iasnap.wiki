The project uses Next.js app directory structure. The main page logic begins with the **`getImages`** function in **`app/page.tsx`** which fetches data from Supabase DB. This data is then passed as props to the client component **`Gallery`**, which stores it in state. The data is filtered based on events from the **`Search`**, **`Select`**, and **`Themes`** components, and finally rendered through the **`Images`** component.

>**`app/`**
>> **`page.tsx`**           # Server component, data fetching\
 **`components/`**
>>> **`Gallery.tsx `**    # Client component, main container\
   **`Search.tsx `**     # Search filtering\
   **`Select.tsx `**     # Dropdown filtering\
   **`Themes.tsx`**      # Category filtering\
   **`Images.tsx`**     # Image grid rendering
