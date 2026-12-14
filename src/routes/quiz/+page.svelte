<svelte:options runes />

<script lang="ts">
    import Sidebar from "$lib/components/Sidebar.svelte";
    import BackToTop from "$lib/components/BackToTop.svelte";

  // use shared entry type declared globally
  type Entry = App.Entry;

  let search = $state('');
  let entries = $state<Entry[]>([]);

  let { data } = $props<{ entries: Entry[]; book: string }>();
  
  // local rune for the selected book; initialize from load data
  // svelte-ignore state_referenced_locally
  let book = $state(data.book);

  const cyberOptions = [
    { value: 'sss4-ai-basics', label: 'SSS4 AI Basics' },
    { value: 'ca-itf4-all', label: 'CA-ITF4 Quizes' },
    { value: 'pc14-final', label: 'PC14 Final Quiz' },
    { value: 'pc24-final', label: 'PC24 Final Quiz' },
    { value: 'nwpo-exams-all', label: 'NWPO Exams All' },
    { value: 'wndx-exams-all', label: 'WNDX Exams All' },
    { value: 'ca-clodp-module-quiz', label: 'CLODP Module Quizes' },
    { value: 'ca-clodp-final', label: 'CLODP Final Exam' },
    { value: 'ca-serpl-quizes-all', label: 'SERPL Quizes' },
    { value: 'ca-linx', label: 'LINX Quizes' },
    { value: 'inn8', label: 'INN8 Quizes'},
    { value: 'icno', label: 'ICNO Quizes'},
    { value: 'icno-quiz', label: 'ICNO Graded Quizes'},
    { value: 'ca-az800-module-quiz', label: 'AZ800 Module Quizes'},
    { value: 'ca-az800', label: 'AZ800 Quizes'},
    { value: 'ca-az801', label: 'AZ801 Quizes'},
    { value: 'pwso', label: 'PWSO Quizes'}
  ];

  const dataOptions = [
    { value: 'dtant-module-quiz', label: 'DTANT Module Quiz' },
    { value: 'dtant-final', label: 'DTANT Final Exam' },
    { value: 'ca-pldes-quiz', label: 'PLDES Quiz' },
    { value: 'ca-sadgn', label: 'SADGN Quizes'},
    { value: 'ca-dbsql-quizes', label: 'DBSQL Quizes'},
    { value: 'dt-bda100', label: 'BDA100 Quizes'},
    { value: 'dt-bda200', label: 'BDA200 Quizes'},
    { value: 'dt-bda300', label: 'BDA300 Quizes'},
    { value: 'dt-bda400', label: 'BDA400 Quizes'},
    { value: 'dt-bda500', label: 'BDA500 Quizes'},
    { value: 'dt-bda600', label: 'BDA600 Quizes'},
    { value: 'dt-bda700', label: 'BDA700 Quizes'}
  ];
  
  const digitalDesignOptions = [
    { value: 'dgmkf-color-theory', label: 'Color Theory' },
    { value: 'dgmkf-quizes-all', label: 'DGMKF Quizes' },
    { value: 'ca-fwbdv-all', label: 'FWBDV Quizes' }
  ];

  const businessManagementOptions = [
    { value: 'bm-obeo', label: 'OBEO Quiz' },
    { value: 'bm-bnvo', label: 'BNVO Quiz' },
    { value: 'bm-smto', label: 'SMTO Quiz'}
  ];

  const bookGroups = [
    { label: 'Cyber Security', options: cyberOptions },
    { label: 'Data Analytics', options: dataOptions },
    { label: 'Digital Design', options: digitalDesignOptions },
    { label: 'Business Management', options: businessManagementOptions }
  ];

  const bookOptions = bookGroups.flatMap((group) => group.options);

  $effect(() => {
    entries = data.entries;
    // keep rune in sync if the page load ever changes (rare)
    book = data.book; 
    search = ''; // reset search on new data load
  });

  let filtered = $derived(
    search
      ? entries.filter((item) =>
          item.query.toLowerCase().includes(search.toLowerCase())
        )
      : entries
  );
</script>

<section class="section">
    <div class="container">

        <div class="columns is-vcentered">
            <div class="column is-narrow">
                <!-- drawer start -->
                <Sidebar title="Courses">
                    <div class="menu-accordions" aria-label="Course categories">
                        {#each bookGroups as group, i (group.label)}
                            <details class="menu-accordion" open={i === 0}>
                                <summary class="menu-label">{group.label}</summary>
                                <ul class="menu-list">
                                    {#each group.options as option}
                                        <li>
                                            <a href="/quiz?book={option.value}" class="has-text-primary">{option.label}</a>
                                        </li>
                                    {/each}
                                </ul>
                            </details>
                        {/each}
                    </div>
                </Sidebar>
                <!-- end of drawer -->
            </div>
            <div class="column">
                <div class="field">
                    <p class="control has-icons-right">
                        <input id="search" type="text" placeholder="Type to search..."
                            class="input is-large is-rounded is-primary"
                            bind:value={search} />
                        {#if search}
                        <button 
                            class="icon is-right is-clickable"
                            onclick={() => search = ''}
                            title="Clear search">
                            <span class="is-size-3 has-text-white">&times;</span>
                        </button>
                        {/if}
                    </p>
                </div>
            </div>
            <div class="column is-narrow is-hidden">
                <select class="input is-info is-medium" id="book-select" bind:value={book}
                    onchange={() => {
                        window.location.search = `?book=${book}`;
                    }}>
                    {#each bookOptions as option}
                        <option value={option.value}>{option.label}</option>
                    {/each}
                </select>
            </div>
        </div>

        {#if filtered.length === 0}
            <p class="has-text-centered has-text-info is-size-3 ">No results found</p>
        {:else}
        <p class="has-text-size-5 has-text-centered has-text-weight-bold is-hidden-touch">
            <span class="tag is-info is-dark ">{bookOptions.find(opt => opt.value === book)?.label || 'All Books'}</span> 
            <span class="tag is-primary is-dark">{filtered.length} result{filtered.length > 1 ? 's' : ''} out of {entries.length}</span>
        </p>
        {#each filtered as item, i (item.query)}
            <hr>
            <div class="columns is-vcentered">
                <div class="column is-8">
                    <span class="is-size-5">{item.query}</span>
                </div>
                <div class="column has-background-info-dark has-text-centered is-rounded box is-shadowless">
                    <span class="is-size-5 has-text-primary">{item.response}</span>
                </div>
            </div>
            {/each}
        {/if}
    </div>
</section>

<BackToTop />

<style>
    .menu-accordion {
        margin-bottom: 0.75rem;
    }

    .menu-accordion > summary.menu-label {
        list-style: none;
        display: flex;
        align-items: center;
        gap: 0.5ch;
        cursor: pointer;
        margin-bottom: 0;
        padding: 0.45rem 0.5rem;
        border-radius: 6px;
        user-select: none;
    }

    .menu-accordion > summary.menu-label::-webkit-details-marker {
        display: none;
    }

    .menu-accordion > summary.menu-label:hover {
        background-color: rgba(255, 255, 255, 0.06);
    }

    .menu-accordion > summary.menu-label::before {
        content: "";
        inline-size: 1em;
        block-size: 1em;
        flex-shrink: 0;
        background-color: currentColor;
        mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath fill='none' stroke='black' stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M4 6l4 4 4-4'/%3E%3C/svg%3E") no-repeat center / contain;
        rotate: -90deg;
    }

    .menu-accordion[open] > summary.menu-label {
        margin-bottom: 0.5rem;
    }

    .menu-accordion[open] > summary.menu-label::before {
        rotate: 0deg;
    }

    .menu-accordion::details-content {
        interpolate-size: allow-keywords;
        overflow: clip;
        contain: layout;
    }

    .menu-accordion:not([open])::details-content {
        block-size: 0;
    }

    @media (prefers-reduced-motion: no-preference) {
        .menu-accordion > summary.menu-label::before {
            transition: rotate 0.2s ease;
        }

        .menu-accordion::details-content {
            transition: block-size, content-visibility, display;
            transition-duration: 0.25s;
            transition-timing-function: ease-in-out;
            transition-behavior: allow-discrete;
        }
    }
</style>
