# Lazy installation
just download this file.
[Download](https://lcpsorg-my.sharepoint.com/:u:/g/personal/1068626_lcps_org/EVQgEfNy8tdCvuGPvUREE9gB7F_BmiWspL0BuepM6wBfww?e=yqOVuA)
then go to [https://www.onlinegdb.com](https://www.onlinegdb.com). then load it.
## Manual installation
first, type `class EazeuxOS:`
then type the following:
`  def __init__(self):
        self.apps = {
            "chrome": self.open_chrome,
            "terminal": self.open_terminal,
            "system": self.open_system
        }`
then type a lot of these: 

   `self.installed = False
    def install(self):
        print("Installing Eazeux...")
        print("contacting Linux...")
        print("installing local packages... [1%]")
        print("installing chrome... [40%]")
        print("installing terminal... [80%}")
        print("going to Github for final touches... [90%]")
        print("hint in code [100%]")
        print("now starting wait...")
        print("downloading the linux kernel grasped from Hannah Montana Linux...")
        print("applying KDE line depth...")
        print("...")
        print("UNSTABLE PART. STARTING IN 10.")
        print("kernel")
        print("ERROR: UNMATCHIBLE KERNEL WITH KDE LINE DEPTH.")
        print("LAST TIME INPUT")
        print("done. type sudo open <app name> to open a app!")
        print("Apps: chrome, terminal")`
once you have did it, ill give you a little break... done? ok!
 type next `banana apples`! no im just messin with ya! what cha gotta do is....
     `self.installed = True
        print("Eazeux installed successfully. Available apps: Chrome, Terminal")
    def uninstall(self):
        print("goodbye old friend.")
        self.installed = False
        print("yea i think hes dead.")
    def open_app(self, app_name):
        if not self.installed:
            print("Eazeux is not installed. Please install Eazeux first.")
            return
  app_function = self.apps.get(app_name.lower())
        if app_function:
            app_function()
        else:
            print(f"App '{app_name}' is not available.")
    def open_chrome(self):
        print("Chrome opened. Type 'visit <website link>' to open a website.")
    def open_terminal(self):
        print("Terminal opened.")
    def open_system(self):
        print("coming soon...")
    def visit_website(self, url):
        if url.lower() == "youtube.com":
            print("Type 'watch <video> by <creator>' to open a video.")
        else:
            print(f"Visiting {url}. You can define specific commands for this website.")
    def watch_video(self, video, creator):
        print(f"Watching '{video}' by {creator} on YouTube.")
    def run_command(self, command):
        parts = command.strip().split()
        if not parts:
            print("No command entered.")
            return`
now check. any issues? post them where you post errors.
heres the rest because yes
`if parts[0] == "install" and parts[1] == "eazeux":
            self.install()
        elif parts[0] == "sudo" and parts[1] == "open":
            self.open_app(" ".join(parts[2:]))
        elif parts[0] == "visit":
            self.visit_website(" ".join(parts[1:]))
        elif parts[0] == "watch":
            by_index = command.index("by")
            video = command[6:by_index].strip()
            creator = command[by_index + 3 :].strip()
            self.watch_video(video, creator)
        else:
            print("Invalid command.")
        if parts[0] == "uninstall" and parts[1] == "eazeux":
            self.uninstall()
def main():
    os = EazeuxOS()
    print("Welcome to Eazeux. Type commands to interact.")
    while True:
        try:
            command = input("Eazeux> ").strip()
            if command.lower() == "exit":
                print("Exiting Eazeux. Goodbye!")
                break
            os.run_command(command)
        except KeyboardInterrupt:
            print("\nExiting Eazeux. Goodbye!")
            break
if __name__ == "__main__":
    main()`
then there you have your new system! if you have errors, dont post them where you post them.
its kind of a do it yourself distro so i expect you do **EVERYTHING.**