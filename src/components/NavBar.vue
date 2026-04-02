<script setup lang="ts">
import Logo from '@/components/navbar-components/AppLogo.vue'
import { Show, SignInButton, SignUpButton, UserButton } from '@clerk/vue'
import { Button } from '@/components/ui/button'
import {
  NavigationMenu,
  NavigationMenuItem,
  NavigationMenuLink,
  NavigationMenuList,
} from '@/components/ui/navigation-menu'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'
import UIContainer from './ui/UIContainer.vue'

// Navigation links array to be used in both desktop and mobile menus
const navigationLinks = [
  { href: '/', label: 'Accueil', active: true },
  { href: '/discover', label: 'Découvrir' },
  { href: '/community', label: 'Communauté' },
  { href: '/about', label: 'À propos' },
]
</script>

<template>
  <header
    class="px-4 md:px-6 w-full fixed top-0 left-0 z-50 bg-background/90 backdrop-blur-sm border-b border-border"
  >
    <UIContainer>
      <div class="flex h-16 justify-between gap-4">
        <!-- Left side -->
        <div class="flex gap-2">
          <div class="flex items-center md:hidden">
            <!-- Mobile menu trigger -->
            <Popover>
              <PopoverTrigger as-child>
                <Button class="group size-8" variant="ghost" size="icon">
                  <svg
                    class="pointer-events-none"
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <path
                      d="M4 12L20 12"
                      class="origin-center -translate-y-[7px] transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.1)] group-aria-expanded:translate-x-0 group-aria-expanded:translate-y-0 group-aria-expanded:rotate-[315deg]"
                    />
                    <path
                      d="M4 12H20"
                      class="origin-center transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.8)] group-aria-expanded:rotate-45"
                    />
                    <path
                      d="M4 12H20"
                      class="origin-center translate-y-[7px] transition-all duration-300 ease-[cubic-bezier(.5,.85,.25,1.1)] group-aria-expanded:translate-y-0 group-aria-expanded:rotate-[135deg]"
                    />
                  </svg>
                </Button>
              </PopoverTrigger>
              <PopoverContent align="start" class="w-36 p-1 md:hidden">
                <NavigationMenu class="max-w-none *:w-full">
                  <NavigationMenuList class="flex-col items-start gap-0 md:gap-2">
                    <NavigationMenuItem
                      v-for="(link, index) in navigationLinks"
                      :key="index"
                      class="w-full"
                    >
                      <NavigationMenuLink :href="link.href" class="py-1.5" :active="link.active">
                        {{ link.label }}
                      </NavigationMenuLink>
                    </NavigationMenuItem>
                  </NavigationMenuList>
                </NavigationMenu>
              </PopoverContent>
            </Popover>
          </div>
          <!-- Main nav -->
          <div class="flex items-center gap-6">
            <a href="#" class="text-primary hover:text-primary/90">
              <Logo />
            </a>
            <!-- Navigation menu -->
            <NavigationMenu class="h-full *:h-full max-md:hidden">
              <NavigationMenuList class="h-full gap-2">
                <NavigationMenuItem
                  v-for="(link, index) in navigationLinks"
                  :key="index"
                  class="h-full"
                >
                  <NavigationMenuLink
                    :active="link.active"
                    :href="link.href"
                    class="text-muted-foreground hover:text-primary border-b-primary hover:border-b-primary data-[active]:border-b-primary h-full justify-center rounded-none border-y-2 border-transparent py-1.5 font-medium hover:bg-transparent data-[active]:bg-transparent!"
                  >
                    {{ link.label }}
                  </NavigationMenuLink>
                </NavigationMenuItem>
              </NavigationMenuList>
            </NavigationMenu>
          </div>
        </div>
        <!-- Right side -->
        <div class="flex items-center gap-2">
          <Show when="signed-out">
            <SignInButton>
              <Button variant="outline">Se connecter</Button>
            </SignInButton>
            <SignUpButton>
              <Button>S'inscrire</Button>
            </SignUpButton>
          </Show>
          <Show when="signed-in">
            <UserButton />
          </Show>
        </div>
      </div>
    </UIContainer>
  </header>
</template>
