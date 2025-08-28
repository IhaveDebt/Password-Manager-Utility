# password_manager.rb
require 'digest'
require 'securerandom'

class PasswordManager
  def initialize
    @passwords = {}
  end

  def generate_password(length = 12)
    chars = [*'A'..'Z', *'a'..'z', *'0'..'9', '!', '@', '#', '$', '%', '&', '*']
    Array.new(length) { chars.sample }.join
  end

  def store(service, password)
    hashed = Digest::SHA256.hexdigest(password)
    @passwords[service] = hashed
    puts "Password stored for #{service} ✅"
  end

  def check_password(service, password)
    if @passwords[service] == Digest::SHA256.hexdigest(password)
      puts "Password for #{service} is correct! 🔐"
    else
      puts "Invalid password for #{service}! ❌"
    end
  end

  def list_services
    puts "Stored services:"
    @passwords.each_key { |service| puts "- #{service}" }
  end
end

# CLI
manager = PasswordManager.new

loop do
  puts "\n=== Password Manager ==="
  puts "1. Generate password"
  puts "2. Store password"
  puts "3. Check password"
  puts "4. List services"
  puts "5. Exit"
  print "Choose option: "
  choice = gets.chomp.to_i

  case choice
  when 1
    print "Length of password: "
    length = gets.chomp.to_i
    puts "Generated Password: #{manager.generate_password(length)}"
  when 2
    print "Service name: "; service = gets.chomp
    print "Password: "; password = gets.chomp
    manager.store(service, password)
  when 3
    print "Service name: "; service = gets.chomp
    print "Password to check: "; password = gets.chomp
    manager.check_password(service, password)
  when 4
    manager.list_services
  when 5
    puts "Goodbye! 👋"
    break
  else
    puts "Invalid option, try again."
  end
end
