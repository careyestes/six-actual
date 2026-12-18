<script>
  import { onMount } from 'svelte';

  /** @type {HTMLDivElement | undefined} */
  let dotEl;
  let visible = $state(false);
  let hovering = $state(false);
  let pressed = $state(false);

  const INTERACTIVE = 'a, button, [role="button"], input, textarea, select, summary, label[for]';

  onMount(() => {
    const finePointer = window.matchMedia('(hover: hover) and (pointer: fine)');
    const forcedColors = window.matchMedia('(forced-colors: active)');

    if (!finePointer.matches || forcedColors.matches) return;

    const root = document.documentElement;

    /** @param {PointerEvent} e */
    const onMove = (e) => {
      if (e.pointerType === 'touch') return;
      if (dotEl) {
        dotEl.style.transform = `translate3d(${e.clientX}px, ${e.clientY}px, 0)`;
      }
      if (!visible) {
        visible = true;
        root.classList.add('has-custom-cursor');
      }

      const target = /** @type {Element | null} */ (e.target instanceof Element ? e.target : null);
      hovering = Boolean(target?.closest(INTERACTIVE));
    };

    /** @param {PointerEvent} e */
    const onDown = (e) => {
      if (e.pointerType === 'touch') return;
      pressed = true;
    };

    const onUp = () => {
      pressed = false;
    };

    const onLeave = () => {
      visible = false;
      pressed = false;
    };

    /** @param {MouseEvent} e */
    const onMouseOut = (e) => {
      if (!e.relatedTarget) onLeave();
    };

    const onMediaChange = () => {
      if (!finePointer.matches || forcedColors.matches) {
        visible = false;
        root.classList.remove('has-custom-cursor');
      }
    };

    window.addEventListener('pointermove', onMove, { passive: true });
    window.addEventListener('pointerdown', onDown, { passive: true });
    window.addEventListener('pointerup', onUp, { passive: true });
    window.addEventListener('mouseout', onMouseOut, { passive: true });
    window.addEventListener('blur', onLeave);
    finePointer.addEventListener('change', onMediaChange);
    forcedColors.addEventListener('change', onMediaChange);

    return () => {
      root.classList.remove('has-custom-cursor');
      window.removeEventListener('pointermove', onMove);
      window.removeEventListener('pointerdown', onDown);
      window.removeEventListener('pointerup', onUp);
      window.removeEventListener('mouseout', onMouseOut);
      window.removeEventListener('blur', onLeave);
      finePointer.removeEventListener('change', onMediaChange);
      forcedColors.removeEventListener('change', onMediaChange);
    };
  });
</script>

<div
  class="cursor-dot"
  class:visible
  class:hovering
  class:pressed
  bind:this={dotEl}
  aria-hidden="true"
>
  <span class="ring"></span>
  <span class="dot"></span>
</div>

<style>
  :global(html.has-custom-cursor),
  :global(html.has-custom-cursor *) {
    cursor: none !important;
  }

  .cursor-dot {
    position: fixed;
    top: 0;
    left: 0;
    z-index: 9999;
    pointer-events: none;
    opacity: 0;
    will-change: transform;
    transition: opacity 0.16s ease;
  }

  .cursor-dot.visible {
    opacity: 1;
  }

  .dot {
    position: absolute;
    top: 0;
    left: 0;
    display: block;
    width: 12px;
    height: 12px;
    margin: -6px 0 0 -6px;
    border-radius: 50%;
    background: var(--color-accent, #92eb9b);
    box-shadow:
      0 0 0 1px rgba(6, 23, 12, 0.4),
      0 0 12px rgba(146, 235, 155, 0.5);
    transition:
      transform 0.15s cubic-bezier(0.16, 1, 0.3, 1),
      box-shadow 0.15s ease;
  }

  /* Concentric grey ring with a 5px offset from the 12px green dot (inner Ø 22px, 1px stroke). */
  .ring {
    position: absolute;
    top: 0;
    left: 0;
    display: block;
    width: 24px;
    height: 24px;
    margin: -12px 0 0 -12px;
    box-sizing: border-box;
    border: 1px solid rgba(176, 182, 190, 0.65);
    border-radius: 50%;
    transition:
      transform 0.18s cubic-bezier(0.16, 1, 0.3, 1),
      border-color 0.18s ease;
  }

  .cursor-dot.hovering .dot {
    transform: scale(1.4);
    box-shadow:
      0 0 0 1px rgba(6, 23, 12, 0.4),
      0 0 16px rgba(146, 235, 155, 0.75);
  }

  .cursor-dot.hovering .ring {
    transform: scale(1.35);
    border-color: rgba(205, 210, 216, 0.85);
  }

  .cursor-dot.pressed .dot {
    transform: scale(0.8);
  }

  .cursor-dot.pressed .ring {
    transform: scale(0.85);
  }

  @media (hover: none), (pointer: coarse), (forced-colors: active) {
    .cursor-dot {
      display: none;
    }
  }
</style>
