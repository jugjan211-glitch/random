import { createClient } from "@/lib/supabase/server"
import { PasswordGenerator } from "@/components/password-generator"
import { PasswordsList } from "@/components/passwords-list"
import { ImportPasswordDialog } from "@/components/import-password-dialog"
import { ThemeToggle } from "@/components/theme-toggle"
import { UserMenu } from "@/components/user-menu"
import { Button } from "@/components/ui/button"
import { Shield, LogIn } from "lucide-react"
import Link from "next/link"

export default async function Home() {
  const supabase = await createClient()
  const {
    data: { user },
  } = await supabase.auth.getUser()

  return (
    <div className="min-h-screen bg-gradient-to-br from-background via-background to-muted/20">
      {/* Header */}
      <header className="border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60">
        <div className="container mx-auto flex h-16 items-center justify-between px-4">
          <div className="flex items-center gap-2">
            <Shield className="h-6 w-6 text-primary" />
            <h1 className="text-xl font-bold">Password Manager</h1>
          </div>
          <div className="flex items-center gap-2">
            <ThemeToggle />
            {user ? (
              <UserMenu user={user} />
            ) : (
              <Button asChild variant="ghost">
                <Link href="/auth/login">
                  <LogIn className="mr-2 h-4 w-4" />
                  Sign In
                </Link>
              </Button>
            )}
          </div>
        </div>
      </header>

      {/* Main Content */}
      <main className="container mx-auto px-4 py-8">
        <div className="space-y-8">
          {/* Hero Section */}
          <div className="text-center space-y-2">
            <h2 className="text-3xl font-bold tracking-tight">Secure Your Digital Life</h2>
            <p className="text-muted-foreground max-w-2xl mx-auto">
              Generate strong passwords and store them securely in your browser or cloud
            </p>
          </div>

          {/* Desktop Layout: Side by Side */}
          <div className="grid gap-8 lg:grid-cols-2">
            {/* Password Generator */}
            <div className="space-y-4">
              <PasswordGenerator />
            </div>

            {/* Import Password */}
            <div className="space-y-4">
              <div className="flex items-center justify-between">
                <h3 className="text-lg font-semibold">Quick Actions</h3>
              </div>
              <ImportPasswordDialog isAuthenticated={!!user} />
              {!user && (
                <p className="text-sm text-muted-foreground">
                  Sign in to save passwords to the cloud and access them from any device
                </p>
              )}
            </div>
          </div>

          {/* Saved Passwords Section */}
          <div className="space-y-4">
            <div className="flex items-center justify-between">
              <h3 className="text-2xl font-bold">Your Passwords</h3>
            </div>
            <PasswordsList />
          </div>
        </div>
      </main>

      {/* Footer */}
      <footer className="border-t mt-16">
        <div className="container mx-auto px-4 py-6 text-center text-sm text-muted-foreground">
          <p>Secure password management with local and cloud storage</p>
        </div>
      </footer>
    </div>
  )
}
